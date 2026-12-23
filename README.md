# Plumb

The platform for Kubernetes upgrade readiness and compatibility checks.

Website: https://plumb.teodororico.com

Plumb answers one question: can this cluster go to that Kubernetes version, and what must be fixed first? It is one shell script. It reads your cluster through `kubectl`, read-only, and installs nothing in it. Names from your cluster are masked on your machine before anything is sent.

## What you need

- `bash`, `kubectl`, `curl`, `git` and `openssl`
- A Plumb account and API key: [sign up](https://app.teodororico.com/signup.html)

## Install

```
git clone https://github.com/teodororicoiii/plumb-cli-release.git
cd plumb-cli-release
./plumb configure        # paste the address and the key from your account
./plumb rules update     # get the signed rules
./plumb rules status     # shows the rules version and a valid signature
```

## Run a check

Run it from wherever you already run `kubectl`.

```
./plumb collect
./plumb upload
./plumb check --target 1.35
```

`./plumb help` lists every command.

## More

- Website: https://plumb.teodororico.com
- Docs: https://plumb.teodororico.com/docs.html
- To get a newer version of the script: `git pull`

## Licence

See [LICENSE](LICENSE). You may use Plumb; you may not change it or pass on changed copies.
