# Build

You will need to patch `simplessh` if your clusters don't use the default ssh port. Specifically

```
diff --git a/cbits/simplessh.c b/cbits/simplessh.c
index 1d48ed1..d9717be 100644
--- a/cbits/simplessh.c
+++ b/cbits/simplessh.c
@@ -137,26 +137,6 @@ struct simplessh_either *simplessh_open_session(
   if(rc) returnLocalErrorSP(HANDSHAKE);

   // Check host in the knownhosts
-  knownhosts = libssh2_knownhost_init(session->lsession);
-  if(!knownhosts) returnLocalErrorSP(KNOWNHOSTS_INIT);
-
-  libssh2_knownhost_readfile(knownhosts, knownhosts_path, LIBSSH2_KNOWNHOST_FILE_OPENSSH);
-
-  hostkey = (char*)libssh2_session_hostkey(session->lsession, &hostkey_len, &hostkey_type);
-  if(hostkey) {
-    struct libssh2_knownhost *host;
-    int check = libssh2_knownhost_check(knownhosts, hostname, hostkey, hostkey_len,
-                                        LIBSSH2_KNOWNHOST_TYPE_PLAIN | LIBSSH2_KNOWNHOST_KEYENC_RAW,
-                                        &host);
-
-    if(check != 0) returnLocalErrorSP(KNOWNHOSTS_CHECK);
-    libssh2_knownhost_free(knownhosts);
-  } else {
-    libssh2_knownhost_free(knownhosts);
-    returnLocalErrorSP(KNOWNHOSTS_HOSTKEY);
-  }
-  // End of the knownhosts checking
-
   return either;
 }
```

# Usage

## Assets

In the working directory of the executables, create an `asset` directory and place the following files into it:

- `config.yaml`
- `id_rsa, id_rsa.pub`: ssh keys
- `priv.key, pub.key`: if you need to dispatch tasks. Generated from `app/keygen`.

## Sample Config

```
known_hosts: /home/username/.ssh/known_hosts
credential:
  public_key: ./assets/id_rsa.pub
  private_key: ./assets/id_rsa
nodes:
    - name: nodeName
      host_name: hostName
      port: nodePort
      user_name: userName
    - name: node2
      host_name: hostName2
      port: port2
      user_name: userName2
private_key_forsign: ./assets/priv.key
```