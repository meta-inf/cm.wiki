In the working directory of the executables, create an `asset` directory and place the following files into it:

- config.yaml
- `id_rsa, id_rsa.pub`: ssh keys
- `priv.key, pub.key`: if you need to dispatch tasks. Generated from `app/keygen`.

# Sample Config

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