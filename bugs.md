● I read all the C sources and checked the VarInt size bug with a small test program against a correct implementation. I didn't change anything. Here's what I found, most serious first.

  Bugs

  1. get_VarInt_size returns the wrong size, so nginxcraft_return sends broken packets (src/minecraft_funcs.c:78)
  It tests value & ~CONTINUE_BIT where it should test value & ~SEGMENT_BITS. My test showed 16,513 wrong answers below 3,000,000: 128 gives 0 (should be 2), and 16384–16511 give 1 (should be 3), and so on.
  - get_disconnect_packet_size and create_disconnect_packet both use these sizes. When the return text length (or the packet length) hits one of the bad values, the length prefix gets overwritten by the text and
    the client receives a malformed disconnect packet.
  - I worked through the byte offsets: the writes stay inside the allocated buffer, so this is a correctness bug rather than a memory overflow. That's only because both functions get the size wrong in the same
    way, so it's fragile.
  - A negative value would loop forever, because the shift keeps the sign bit. It's not reachable today.

  2. nginxcraft is effectively on in every stream server (src/ngx_stream_nginxcraft_module.c:97, :116)
  enabled starts as NGX_CONF_UNSET (-1), and there's no merge function. !nscf->enabled is false for -1, so the parser runs on every stream server, on any port, even with no nginxcraft directive.
  - For protocols where the server speaks first (SMTP, MySQL, etc.), preread waits for client bytes that never come, so connections stall until preread_timeout (30s by default).
  - Because there's no merge, a main-level nginxcraft on; is also never inherited.
  - The example nginx.conf relies on this: its default server uses $minecraft_server without nginxcraft on. Fixing it means adding a merge (ngx_conf_merge_value(conf->enabled, prev->enabled, 0)) and updating the
    docs to require nginxcraft on in the default server.

  3. A handshake split across TCP packets is not retried (src/parse_minecraft.c:131-141)
  Any parse failure, including "not enough data yet", returns NGX_DECLINED, so preread gives up. If the handshake arrives in more than one read, the connection goes to the default server. It should return
  NGX_AGAIN when the data is incomplete, like ssl_preread does. parse_packet also never checks the declared packet length against what has arrived, so it can't tell "incomplete" from "invalid".

  4. $minecraft_server is the raw, unchecked hostname (src/parse_minecraft.c:151-157)
  Routing uses the host after ngx_stream_validate_host (lowercased, trailing dot removed). The variable instead exposes the client's raw bytes. As a result:
  - map $minecraft_server lookups are case-sensitive and can contain NUL bytes or other arbitrary bytes.
  - Forge clients append \0FML\0, \0FML2\0 or \0FML3\0 to the hostname. validate_host rejects that, so Forge clients always fall through to the default server.
  - The README example puts $minecraft_server into the JSON text of nginxcraft_return. A client can inject JSON into its own disconnect message. That only affects the client that sent it, so the impact is low.

  5. $minecraft_version is cut off for large negative values (src/parse_minecraft.c:169, :176)
  The 11-byte buffer can't hold -2147483648 plus the terminator, so it becomes -214748364. It's minor and cosmetic, and the write is still bounded.

  Minor / undefined behaviour

  - Signed shift overflow: readVarInt (minecraft_funcs.c:47) shifts an int left by 28 bits, which overflows for high bytes. Cast to uint32_t before shifting.
  - Pointer arithmetic before the validity check: parse_handshake (minecraft_funcs.c:190) computes serv_Address.data - data before checking valid, so it can subtract from a NULL pointer.
  - Address limit includes the length prefix: the > 255 check (minecraft_funcs.c:197) counts the VarInt prefix, so the real limit on the address is 253–254 bytes rather than 255.
  - Return handler replaces the parser's context: ngx_stream_return_handler (return_module.c:51-57) installs a fresh ctx over the one from preread, so $minecraft_* read after that point comes back empty.
  - Repeated allocations: each time the preread handler runs, ngx_stream_nginxcraft_parse allocates new buffers from the pool. That's a small per-connection waste.

  Checked and found safe

  - read_mc_string: its bounds check (after #5) is correct.
  - mc_str2ngx_str: bounded correctly.
  - The 2-byte port read: checked against the remaining length before reading.
  - The NULL checks in the variable getters: in place.

  I didn't find any remote memory-corruption bug. The most important to fix are #1, #2 and #3. Want me to go ahead and fix them?