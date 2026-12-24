# Quarry
[Quarry](https://quarry.wmcloud.org/) is a web service that allows to perform SQL 
queries against Wikipedia and sister projects databases.

## Setting up a local dev environment ##

# docker-compose
Quarry uses [Docker](https://docs.docker.com/engine/install/) to set up a local
environment. You can set it up by:

1. [Download](https://docs.docker.com/engine/install/) and install Docker and
   [docker-compose](https://docs.docker.com/compose/) (already ships with docker on Windows and Mac)
3. Clone the [Quarry repository](https://github.com/wikimedia/analytics-quarry-web)
4. Run `docker-compose up`

A web server will be setup, available at http://localhost:5000. Change to python
files will trigger an automatic reload of the server, and your modifications
will imediatelly be taken into account.
A worker node is also created to execute your queries in the background (uses the
same image). Finally, redis and two database instances are also started.

To stop, run `docker-compose stop` or hit CTRL-C on the terminal your docker-compose
is running in. After that, to start with code changes, you'll want to `docker-compose down`
to clean up. Also, this creates a docker volume where sqlite versions of query
results are found. That will not be cleaned up unless you run `docker-compose down -v`

# minikube
It is possible to run a quarry system inside [minikube](https://minikube.sigs.k8s.io/docs/)!
At this time, you need to set it up with a cluster version before 1.22, most likely.

First build the containers:
```
eval $(minikube docker-env)
docker build . -t quarry:01
cd docker-replica/
docker build . -t mywiki:01
```

You will need to install minikube (tested on minikube 1.23) and [helm](https://helm.sh) and kubectl on your system. When you are confident those are working, start minikube with:
 - `minikube start --kubernetes-version=v1.23.15`
 - `minikube addons enable ingress`
 - `kubectl create namespace quarry`
 - `helm -n quarry install quarry helm-quarry -f helm-quarry/dev-env.yaml`

The rest of the setup instructions will display on screen as long as the install is successful.

# local databases
Both local setups will create two databases.

One database is your quarry database the other is a wikireplica-like database
named `mywiki`. This (or `mywiki_p`) is the correct thing to enter in the
database field on all local test queries.

The other database is the Quarry internal db. In your local environment, you can query Quarry internal db itself. Use then
"quarry" as database name.

### Updating existing containers ###

If you had already run a dev environment (that is, ran `docker-compose up`) you might want to update
the containers with the new dependencies by running `docker-compose build` before running
`docker-compose up` again.

### Direct Local Development (Non-Containerized) ###

If you prefer to run the Flask application directly on your machine without Docker, you must first set up the Python environment using Poetry.

**Install Poetry:**
```bash
pip install poetry
```

**Install Dependencies:** Run this command from the project root. It will create a local virtual environment and install all required packages.
```bash
poetry install
```

**Activate Shell and Run:** Run your application (e.g., for testing or running locally):
```bash
poetry shell
flask run
```

**Note:** You may need to run local Redis and database services separately to avoid ConnectionErrors.

## Useful commands ##

To pre-compile nunjucks templates:
`npm run build`

See also commands listed in the mainters documentation:
https://wikitech.wikimedia.org/wiki/Portal:Data_Services/Admin/Quarry

## Comment to Phabricator ##

To have a PR make comments to an associated phabricator ticket have the last line of the commit look like:

Bug: <ticket number>

For example:
Bug: T317566

## git-crypt ##

[git-crypt](https://github.com/AGWA/git-crypt) is used to encrypt the config.yaml file.
We're using the "symmetric key mode" of git-crypt, with a single secret key.

To decrypt ask a maintainer for the secret key and:
```
git clone https://github.com/toolforge/quarry.git
cd quarry
git-crypt unlock <path to secret key>
```

A copy of the decryption key is stored in [Pwstore](https://wikitech.wikimedia.org/wiki/Pwstore).

## Deploying to production ##

From `quarry-bastion.quarry.eqiad1.wikimedia.cloud`:

```
git clone https://github.com/toolforge/quarry.git
cd quarry
git checkout <branch> # If not deploying main
git-crypt unlock <path to encryption key>
bash deploy.sh
```

Openstack resources will be owned by the quarry-deploy service account. Credentials for
that user can be found in [Pwstore](https://wikitech.wikimedia.org/wiki/Pwstore) in the
quarry-deploy file.

### Testing and deploying a Pull Request ###

After a PR has been reviewed, and if the CI runs successfully, the current
procedure is to deploy it to production _before_ merging the PR, so that you can
verify that it is working correctly.

This procedure makes sure that we never merge non-working code to `main`, but
you have to be careful because if you deploy a branch that is stale, you might
undo some recent changes deployed by somebody else.

* Make sure your PR is not stale:
* Github should note that the PR has updates or conflicts and offer to fix them.
* Alternatively:
  * `git checkout main`
  * `git pull`
  * `git checkout <branch>`
  * `git fetch`
  * `git rebase origin/main`
  * `git push --force`
* Wait for the CI to build the image
* Deploy with `bash deploy.sh`
* If everything works, merge the PR. No need to redeploy after merging.
* If something breaks, revert your change:
  * `git checkout main`
  * `git pull`
  * Re-deploy with `bash deploy.sh`

### Fresh deploy ###
For a completely fresh deploy, an nfs server will need to be setup. Add its hostname to helm-quarry/prod-env.yaml.
And an object store will need to be generated for the tofu state file. Named "tofu-state"
And setup mysql:
`mysql -uquarry -h <trove hostname created in by tofu> -p < schema.sql`

After a fresh deploy, go to Horizon and point the web proxy at the new cluster.


## upgrade or replace existing deploy ##
1) Copy the primary tofu file (today that is tofu/127b.tf) to a new name, e.g. 127c.tf
2) In the new file, search and replace the old name with the new name (s/127b/127c/g)
3) Remove the 'resource "local_file" "kube_config"' definition from the old .tf file

Now you have an existing blue deployment (127b) and a potential green
deployment (127c).

Now when you run deploy.sh, tofu will ignore the old (blue) magnum cluster, and
build a new (green) cluster next to it. The old kube.config file will be overwritten
with the bindings for the new cluster, and ansible will deploy paws to the new cluster.

If you get to the end of that without warnings, then you have two largely
interchangeable clusters. Adjust the web proxy entry in Horizon to point
to node-0 in the new magnum cluster and make sure it works. If it doesn't flip
the proxy back, destroy the new (green) magnum cluster and repeat as needed.

If all is well, then remove the old/blue tofu file (127.b.tf) and re-deploy,
and which point the blue cluster will be torn down by tofu and the remaining
setup left intact.

The failover between clusters is largely harmless to users since most state is
stored outside the cluster.

## load-balanced deployment via octavia load-balancer ##

The above instructions say "Adjust the web proxy entry in Horizon to point
to node-0 in the new magnum cluster" which should work! However, we can do
a bit better.

Modern Magnum creates an octavia load-balancer in front of the kubernetes
cluster which we are bypassing by pointing our proxy at a single worker node.
Because of chicken/egg issues with magnum and tofu it is difficult to
automatically deploy with the load balancer, but this can be configured manually.

The magnum-created load balancer will have a name like

'k8s-clusterapi-cluster-magnum-system-kube-i98u3-kubeapi'

It will already have a listener constructed, which wraps the k8s
api. You can ignore that one.

To configure it to balance our new k8s cluster, we need to add
a new listener and a pool.

1) Add a listener named 'http' that listens on http/port 80 and adds
   "X-Forwarded-For=True"
2) Add a pool (also named 'http') to that listener with SOURCE_IP algorithm
3) add every k8s worker to that pool for port 32700
4) add a health monitor, also for http

Now you can point the web proxy to port 80 on the load balancer rather than
directly at a kubernetes worker. That doesn't really eliminate SPOFs but it
will balance traffic among the different worker nodes which may be useful.


## troubleshooting ##
If ansible doesn't detect a change for quarry helm the following can be run:
`helm -n quarry upgrade --install quarry helm-quarry -f helm-quarry/prod-env.yaml`

For shell access, a debug pod can be created on a running node with something lie
$ kubectl debug node/quarry-127a-g4ndvpkr5sro-node-0 -it --image debian:stable
