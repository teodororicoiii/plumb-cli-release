# Plumb

The platform for Kubernetes upgrade readiness and compatibility checks.

Plumb answers one question: can this cluster go to that Kubernetes version, and what must be fixed first?

- **One shell script.** Nothing is installed in your cluster.
- **Read-only.** It reads your cluster through the `kubectl` you already have.
- **Names masked.** Names from your cluster are replaced by placeholders on your machine before anything is sent.
- **No new permissions.** It uses the access your `kubectl` already has.

Website: https://plumb.teodororico.com · Docs: https://plumb.teodororico.com/docs.html

![The five online steps: collect, upload, check, download, unmask. Offline mode has two: collect, then check with --local.](images/steps.svg)

> Plumb is in beta. The Free plan is open now. Team and Platform are available from March 1, 2027.

## Contents

- [What you need](#what-you-need)
- [Install](#install)
- [Run a check](#run-a-check)
- [What you get](#what-you-get)
- [Add-on checks (Beta)](#add-on-checks-beta)
- [What is sent, and what stays with you](#what-is-sent-and-what-stays-with-you)
- [Offline mode (Platform plan)](#offline-mode-platform-plan)
- [Supported versions](#supported-versions)
- [Other commands](#other-commands)
- [Exit codes](#exit-codes)
- [Help and updates](#help-and-updates)

## What you need

- `bash`, `kubectl`, `curl` and `git`. It runs on Linux and macOS.
- A Plumb account and API key: [sign up](https://app.teodororico.com/signup.html)
- For offline mode only: `openssl`

## Install

```
git clone https://github.com/teodororicoiii/plumb-cli-release.git
cd plumb-cli-release
./plumb configure
```

`plumb configure` asks for two things. Both are on your account page:

| It asks for | What to type |
|---|---|
| Service address | `https://api.teodororico.com` |
| API key | Your key. It starts with `plb_` |

You do this once. On the Free and Team plans you are now ready: your checks run online, so no rules are needed on your machine.

## Run a check

Run it from wherever you already run `kubectl`. It reads the cluster your `kubectl` points at.

```
./plumb collect
./plumb upload
./plumb check --target 1.38
./plumb download
./plumb unmask -r KEEP-reference-<run id>.yaml -i report-<run id>-to-1.38.html
```

| Step | Command | What it does |
|---|---|---|
| 1 | `collect` | Reads the cluster, read-only, and writes three files. Nothing is sent. |
| 2 | `upload` | Sends the masked file. It asks before it sends. |
| 3 | `check --target <version>` | The service checks your upload against the version you want to go to. |
| 4 | `download` | Fetches the HTML report and the to-do file. Names are still placeholders. |
| 5 | `unmask` | Puts your real names back, on your machine only. |

You do not need to remember this. Every command ends by printing the next one, with your real run ID filled in. A run ID looks like `PLB-7K3Q-9F2A`.

One upload can be checked against several target versions. To put real names into the to-do file too:

```
./plumb unmask -r KEEP-reference-<run id>.yaml -i todos-<run id>-to-1.38.csv
```

This is a check of a one-node k3s lab cluster. The names in it are placeholders:

![Terminal output of a check: the 18-point pre-flight check, the result table and the verdict BLOCKED](images/terminal-check.png)

## What you get

Every check ends with one of three verdicts and a list of what to do.

| Verdict | Meaning |
|---|---|
| NO BLOCKERS FOUND | Nothing critical or high was found, and nothing critical or high is left to check by hand |
| REVIEW NEEDED | Nothing critical or high was found, but critical or high items must be checked by hand |
| BLOCKED | Something critical or high was found. Fix it before you upgrade |

An online check gives you two files:

- **An HTML report** with three tabs: Dashboard, To-dos and Upgrade steps. It is one file; open it in a browser.
- **A to-do file** (`.csv`) that opens in a spreadsheet.

Each to-do is either **found in your file**, or **to check by hand** with the command to run. Each one names its source, so you can read the Kubernetes page it comes from.

The report of the same lab cluster, as it arrives, with placeholders:

![The Dashboard tab of a report: the verdict, the upgrade path one minor version at a time, and the 18-point pre-flight check](images/report-dashboard.png)

![The To-dos tab of a report: items found in the file, then items to check by hand](images/report-todos.png)

## Add-on checks (Beta)

From `plumb` 0.29.0, a check also looks at the common add-ons in your cluster. It is on every plan in an online check, and it uses no AI.

For each add-on it recognises, Plumb compares the version you run with the Kubernetes versions that add-on's own project lists for that release. Each result links to the project's page.

| Result | Meaning | In your to-do list |
|---|---|---|
| Listed for this path | The project lists your version for every step to the target | No |
| Upgrade advised | Your version is not listed for the target, and a newer one is | Yes, medium |
| Not listed yet | No release of the add-on lists the target yet | Yes, low |
| Check by hand | The project publishes no table Plumb can use | No, it is named with where to look |
| Packaged with the distribution | It follows the version you upgrade to, such as CoreDNS on k3s | No |

**Not listed means the project has not tested it, not that it is broken.** An add-on result never makes a check BLOCKED by itself.

| Recognised today | |
|---|---|
| With version ranges | cert-manager, ingress-nginx, metrics-server, Calico, Cilium, Argo CD, Longhorn, Velero, Istio, Kyverno |
| Named, to check by hand | Prometheus Operator, MetalLB |
| Packaged with k3s | CoreDNS, Traefik, local-path-provisioner, metrics-server, ServiceLB |

Add-ons are recognised by their public image names. Your own applications, and add-ons not in this list, are counted and not checked. The 18-point pre-flight check is unchanged.

Beta: please report a result that looks wrong.

## What is sent, and what stays with you

![plumb collect writes three files. Only the masked file is sent. The reference file and the unmasked copy stay on your machine.](images/files.svg)

| File | What it holds | Sent? |
|---|---|---|
| `UPLOAD-masked-<run id>.yaml` | Component names and versions. Every name you chose is a placeholder, such as `node-0001` | Only when you run `plumb upload` |
| `KEEP-reference-<run id>.yaml` | Which placeholder stands for which name | Never |
| `KEEP-unmasked-<run id>.yaml` | What was collected, before masking | Never |

What `collect` does:

- It uses only read-only `kubectl` commands: `get`, `api-versions`, `auth can-i` and `config view`.
- It uses no network connection other than `kubectl`'s own.
- It never reads Secrets, ConfigMaps, environment variables or logs.
- What your `kubectl` may not read is marked "not collected" and becomes a check by hand.

Three things to know:

- **Read the file before you send it.** The masked file is plain text. `./plumb collect --verify` also proves that masking changed names only.
- **The name and the note are sent as you type them.** `plumb upload -n <name> -a <note>` does not mask them, so leave real system, project and company names out. To label a run for yourself, use `plumb collect --label <text>`: it is saved only in the two files you keep.
- **You can remove a run.** `./plumb delete <run id>` deletes it from the service, with its checks.

The script is one readable file. You can scan it before you run it.

## Offline mode (Platform plan)

In offline mode the check runs on your own machine and nothing is uploaded. It needs the signed rules and `openssl`. It is not supported on the Free and Team plans.

Get the rules once, and again when a new version is out:

```
./plumb rules update     # get the signed rules and the add-ons table
./plumb rules status     # shows their version and a valid signature for each
```

Then a check is two steps:

```
./plumb collect
./plumb check --target 1.38 --local
```

`plumb` installs the rules and the add-ons table only when their signatures are valid. An offline check shows its result in the terminal and writes a to-do file that already has your real names. The HTML report comes from an online check.

## Supported versions

| | Kubernetes versions |
|---|---|
| The cluster you check | 1.29 to 1.37 |
| The target you ask about | 1.30 to 1.38 |

Plumb is built for on-premise Kubernetes. The rules are read from the official Kubernetes release notes, and each one cites its source. Support for a new Kubernetes release follows after it is out.

## Other commands

| Command | What it does |
|---|---|
| `./plumb list` | Shows your runs and their checks, here and on the service |
| `./plumb summary <run id>` | Shows the result of a check again, in the terminal |
| `./plumb delete <run id>` | Deletes one run from the service, with its checks |
| `./plumb help` | Lists every command. `./plumb help <command>` shows its options |
| `./plumb version` | Shows the version of the script |

A command that is not set up yet prints "Echo build" near the top: it shows sample steps and sends nothing. A real one prints "This command is real".

## Exit codes

For use in a script or a pipeline:

| Code | Meaning |
|---|---|
| 0 | It worked |
| 1 | It failed |
| 2 | The command was written wrongly |
| 3 | A check ended BLOCKED |

## Help and updates

- Plans and limits: https://plumb.teodororico.com/#pricing
- Questions: use Contact on https://plumb.teodororico.com
- To get a newer version of the script: `git pull`

## Licence

See [LICENSE](LICENSE). You may use Plumb; you may not change it or pass on changed copies.
