# Use Cases for kufast
This page lists some of the default use cases for kufast to reproduce. In general, the creation of objects can also
be done in an interactive way by passing `--interactive` to the command. This can be seen as an additional
help for complicated creation operations.

### Create and Manage a Tenant
A tenant is actually just a ServiceAccount user to be created in your default namespace.
Upon creation, the user cannot do anything, except getting his own information.
To do this, the user gets a role and a role-binding within the default namespace. However, you can expand a tenant with
tenant-targets to give it permissions to deploy pods to multiple nodes within your cluster.

A tenant will be created with the following command:
```bash
# Create the tenant tenant1 and place its credentials at ..
kufast create tenant tenant1 -o ..

# Example output:
#Warning: No tenant-target specified! Consider to regenerate the tenants credentials after you created one to avoid side effects!
#Config for tenant tenant4 written to ../tenant4.kubeconfig
#Complete!

#List all tenants within the application
kufast list tenants

# Example output:
#+------------------+-----------+------------------+--------------------------------+
#| NAME             | NAMESPACE | # TENANT TARGETS | CREATED AT                     |
#+------------------+-----------+------------------+--------------------------------+
#| tenant4-user     | default   |                0 | 2023-05-14 13:52:00 +0200 CEST |
#+------------------+-----------+------------------+--------------------------------+
#Get a specific tenant to get more information about this tenant
kufast get tenant tenant1

# Example output:
#+--------------+--------------+
#| ATTRIBUTE    | VALUE        |
#+--------------+--------------+
#| Name         | tenant4-user |
#| Node Access  | []           |
#| Group Access | []           |
#+--------------+--------------+
```
As already mentioned in the beginning, a tenant cannot be used for anything before you added a tenant target to it.
 You can either do that directly while you create a tenant or later with the tenant-target command. (See "Create and Manage tenant-targets").

Within a tenant, the only attribute that can be updated is its default tenant-target. If the user omits the `--target`
flag during an operation, this option will be selected instead. Make sure your tenant has at least one tenant-target
before you continue.
```bash
# Set tenant default to w2. ONLY Works, if w2 is a valid tenant-target.
# if you want to try this, please set the tenant target first!!!
kufast update tenant-default w2

#Example output:
#Complete!

# After changing the tenant-default, you should regenerate the credentials of the 
# tenant, as the default is encoded into the tenant-credentials as a fallback.
kufast get tenant-creds tenant4 -o ..

#Example output:
#Config for tenant tenant4 written to ../tenant4.kubeconfig
#Complete!
```
This will set the tenant default to w2.

Finally, if you want to delete a tenant. You can use the following. Please note, that deleting the tenant
will also result in deleting all of his pods, tenant-targets etc.
```bash
#Issue the delete command
kufast delete tenant tenant4

#Example output:
#Tenant will be deleted along with all deployment-targets, continue(yes/No)?
#>> yes
#Complete!

# Check if the tenant is really gone:
kufast list tenants

#Example output:
#+------------------+-----------+------------------+--------------------------------+
#| NAME             | NAMESPACE | # TENANT TARGETS | CREATED AT                     |
#+------------------+-----------+------------------+--------------------------------+
#+------------------+-----------+------------------+--------------------------------+
```
For more details, please consult [our docs](root).
### Create and Manage Targets
Targets are places, a tenant can theoretically deploy to, if the right is assigned to him. A target is either a single node or
a group of nodes. Group of nodes are also referred to as target-groups.

Let's begin by looking at the targets that are already exist in your system.
```bash
# List all targets in the system. Omiting the --all flag lists the targets of a tenant.
kufast list targets --all

#Example output:
#+------------+-------+
#| NAME       | TYPE  |
#+------------+-------+
#| m1         | node  |
#| w1         | node  |
#| w2         | node  |
#+------------+-------+
```
This is an example output, when using kufast for the first time. As you can see, all nodes in your cluster are a target
already and can be used in a tenant-target (See below) to enable a tenant to 
deploy pods to it.

At the moment there is an important limitation to choosing nodes as direct targets. The nodename must be alphanumeric.
If your nodes do not comply to this, you cannot directly deploy to this node, but 
you still can be the use of tenant-groups. A tenant group assigns a new name to your tenant and therefore allows you to
assign a compliant name to it. You can also group multiple nodes together, if the nodes have the same purpose.

You can create and manage target-groups like this:
```bash
#Create a new target-group
kufast create target-group datacenter w1 w2

#Example output:
#Complete!

#Check that your new target group is in place
./kufast list targets --all

#Example output:
#+------------+-------+
#| NAME       | TYPE  |
#+------------+-------+
#| m1         | node  |
#| w1         | node  |
#| w2         | node  |
#| datacenter | group |
#+------------+-------+

# update your target group
kufast update target-group datacenter w1

#Example output:
#Complete!

# Delete your target group
kufast delete target-group target-group datacenter

#Example output:
#Targetgroup will be deleted! Spaces with that target group remain intact but are unable to deploy! Continue (yes/No)
#>> yes
#Complete!
```
For more details, please consult [our docs](root).

### Create and Manage tenant-targets
A tenant target gives the tenant the right to deploy pods to a certain target. The tenant-target is a namespace in Kubernetes that can be limited by ResourceQoutas,
LimitRanges, Network Policies and to which node they can deploy to.

A tenant target can be created like this:
```bash
#Create a new tenant-target for tenant t4
kufast create tenant-target w2 --tenant tenant4 --memory 1Gi --cpu 500m --storage 10Gi --pods 4

#Example output:
#Complete!
#If this was the first tenant-target for this tenant, you should regenerate his
#credentials to have the tenant-default encoded into the credential file
#(See tenant management for more information)
kufast get tenant-creds tenant4 -o ..

#Example output:
#Config for tenant tenant4 written to ../tenant4.kubeconfig
#Complete!

#List all tenant-targets of a tenant
kufast list tenant-targets --tenant tenant4

#Example output:
#+------------+-------------+-----------+--------------+---------------+
#| NAME       | STATUS      | CPU LIMIT | MEMORY LIMIT | STORAGE LIMIT |
#+------------+-------------+-----------+--------------+---------------+
#| tenant4-w2 | {Active []} | "500m"    | "1Gi"        | "10Gi"        |
#+------------+-------------+-----------+--------------+---------------+

#Get more information about a specific tenant-target
kufast get tenant-target w2 --tenant tenant4

#Example output:
#+---------------+------------------+
#| ATTRIBUTE     | VALUE            |
#+---------------+------------------+
#| name          | tenant4-w2       |
#| Status        | Active           |
#+---------------+------------------+
#| CPU-Limit     | Limit: "500m"    |
#|               | Requests: "500m" |
#| Memory-Limit  | Limit: "1Gi"     |
#|               | Requests: "1Gi"  |
#| Storage-Limit | Limit: "10Gi"    |
#|               | Requests: "10Gi" |
#+---------------+------------------+
#| Used CPU      | 0                |
#| Used Memory   | 0                |
#| Used Storage  | 0                |
#+---------------+------------------+
#| # Pods        | 0                |
#+---------------+------------------+

```
The target within a tenant target always have to be alphanumeric. If your target does not comply with
this requirement, you can consider to use a taget-group (See above under managing targets).

A tenant-target can be updated later. Please note, that the new limits only count towards new pods,
if you reduce the limits, the existing pods will be unaffected and you will have to terminate them manually.
```bash
#Update a tenant-target
kufast update tenant-target w2 --tenant tenant4 --memory 2Gi --cpu 800m --storage 10Gi

#Example output:
#Complete!

#View results
kufast get tenant-target w2 --tenant tenant4

#Example output:
#+---------------+------------------+
#| ATTRIBUTE     | VALUE            |
#+---------------+------------------+
#| name          | tenant4-w2       |
#| Status        | Active           |
#+---------------+------------------+
#| CPU-Limit     | Limit: "800m"    |
#|               | Requests: "800m" |
#| Memory-Limit  | Limit: "2Gi"     |
#|               | Requests: "2Gi"  |
#| Storage-Limit | Limit: "10Gi"    |
#|               | Requests: "10Gi" |
#+---------------+------------------+
#| Used CPU      | 0                |
#| Used Memory   | 0                |
#| Used Storage  | 0                |
#+---------------+------------------+
#| # Pods        | 0                |
#+---------------+------------------+
```
Finally, you can delete a tenant target by doing the following. This will delete all pods deployed to this
tenant-target.

```bash
#Delete a tenant-target
kufast delete tenant-target w2 --tenant tenant4

#Example output:
#Namespaces will be deleted together with all users and pods! Continue? (No/yes)
#>> yes
#Complete!

#View results
kufast list tenant-targets --tenant tenant4
#Example output:
#+------+--------+-----------+--------------+---------------+
#| NAME | STATUS | CPU LIMIT | MEMORY LIMIT | STORAGE LIMIT |
#+------+--------+-----------+--------------+---------------+
#+------+--------+-----------+--------------+---------------+
```
For more details, please consult [our docs](root).
### Create a New Pod (simple)
In this part, we describe the simple creation of a new pod. Some operations need more preperation to delete them. You
can find the specifications for this below.

The creation of a pod contains of the selection if the image and the computing power requirements it has. This section
only creates pods that are available to the public. For private images consult the section below.
```bash
#Create a new pod -k uses the credentials of the tenant
#instead of our admin credentials at the default location.
kufast create pod nginx nginx --cpu 200m --memory 512Mi --storage 3Gi -k ../tenant4.kubeconfig
#Example output:
#Complete!

#List all pods of a tenant
kufast list pods -k ../tenant4.kubeconfig

#Example output:
#+-------+------------+---------+-------------+
#| NAME  | NAMESPACE  | STATUS  | POD MESSAGE |
#+-------+------------+---------+-------------+
#| nginx | tenant4-w2 | Running |             |
#+-------+------------+---------+-------------+

#Get information about a specific pod
kufast get pod nginx --target w2 -k ../tenant4.kubeconfig

#Example output:
#+------------------+-------------------+
#| ATTRIBUTE        | VALUE             |
#+------------------+-------------------+
#| Name             | nginx             |
#| Tenant-Target    | tenant4-w2        |
#| Status           | Running           |
#| Deployed on      | w2                |
#+------------------+-------------------+
#| CPU-Limit        | Limit: "200m"     |
#|                  | Requests: "200m"  |
#+------------------+-------------------+
#| Memory-Limit     | Limit: "512Mi"    |
#|                  | Requests: "512Mi" |
#+------------------+-------------------+
#| Storage-Limit    | Limit: "3Gi"      |
#|                  | Requests: "3Gi"   |
#+------------------+-------------------+
#| Attached Storage |                   |
#| Deployed Image   | nginx             |
#| Restart Policy   | Always            |
#| IP Address       | xx.xxx.xxx.xxx    |
#+------------------+-------------------+
#
#Event Messages:
#<Container events>
```
After a pod has been deployed, it cannot be updated. However, you can exec into a pod to make
some commands to the command line and view the logs of the pod. The events of a pod are available
under the `kufast get pod` command, as shown above.
```bash
#Exec into a pod
kufast exec nginx -k ../tenant4.kubeconfig

#Example output:
# ls
#ls
#bin   docker-entrypoint.d   home   media  proc  sbin  tmp
#boot  docker-entrypoint.sh  lib    mnt    root  srv   usr
#dev   etc                   lib64  opt    run   sys   var
# exit

#View logs of a pod
kufast get logs nginx --target w2  -k ../tenant4.kubeconfig

#Example output:
#<Log output>
```
You can delete pods with the following command:
```bash
#Delete a pod
kufast delete pod nginx -k ../tenant4.kubeconfig

#Example output:
# Complete!

#View results
kufast list pods -k ../tenant4.kubeconfig

#Example output:
#+------+-----------+--------+-------------+
#| NAME | NAMESPACE | STATUS | POD MESSAGE |
#+------+-----------+--------+-------------+
#+------+-----------+--------+-------------+
```
The pod might be visible and in the system for another minute or so. After it has been deleted, its capacity
can be used for new pods.

For more details, please consult [our docs](root).
### Create and Manage Secrets
Secrets can be used, to pass environemnt variables, e.g. like passwords to a pod. The usage of a secret within a pod is
described in the advanced pod creation section.
```bash
#Create a secret
kufast create secret secret1 -k ../tenant4.kubeconfig 

#Example output:
#Enter your secret here: <Input is hidden>
#Complete!

#List all secrets
kufast list secrets -k ../tenant4.kubeconfig

#Example output:
#+---------------------+------------+-------------------------------------+--------------------------------+
#| NAME                | NAMESPACE  | TYPE                                | CREATED AT                     |
#+---------------------+------------+-------------------------------------+--------------------------------+
#| default-token-fskrg | tenant4-w2 | kubernetes.io/service-account-token | 2023-05-14 15:49:11 +0200 CEST |
#| secret1             | tenant4-w2 | Opaque                              | 2023-05-14 16:03:14 +0200 CEST |
#+---------------------+------------+-------------------------------------+--------------------------------+

#Get details on a specific secret
kufast get secret secret1 -k ../tenant4.kubeconfig

#Example output:
#+-----------+-------------+
#| ATTRIBUTE | VALUE       |
#+-----------+-------------+
#| Name      | secret1     |
#| Namespace | tenant4-w2  |
#| Data      | testtest123 |
#+-----------+-------------+
```
Please use only secrets created with kufast when creating pods with kufast. We are using a specific key
within the secret resource to read from a secret later.

A special case are deploy-secrets. If a tenant wishes to deploy from a private registry, he needs a deploy-secret. This
secret is created by reading a dockerconfig into a secret, through `kufast create deploy-secret`.
The deploysecret must be presented upon pod creation to draw
a private image from the docker registry. The usage of a secret within a pod is described in the advanced pod creation 
section.

Kufast treats a deploy-secret as any regular secret, while it has specific commands for creation and
for getting its content. You can create and read deploy secrets like this:
```bash
#Login to generate docker config.json
docker login

#Create a deploy-secret
kufast create deploy-secret deploy -k ../tenant4.kubeconfig --input ~/.docker/config.json
#Example output:
#Complete!

#List all secrets
./kufast list secrets -k ../tenant4.kubeconfig

#Example output:
#+---------------------+------------+-------------------------------------+--------------------------------+
#| NAME                | NAMESPACE  | TYPE                                | CREATED AT                     |
#+---------------------+------------+-------------------------------------+--------------------------------+
#| default-token-fskrg | tenant4-w2 | kubernetes.io/service-account-token | 2023-05-14 15:49:11 +0200 CEST |
#| deploy              | tenant4-w2 | kubernetes.io/dockerconfigjson      | 2023-05-14 16:09:29 +0200 CEST |
#| secret1             | tenant4-w2 | Opaque                              | 2023-05-14 16:03:14 +0200 CEST |
#+---------------------+------------+-------------------------------------+--------------------------------+

#Get details on a specific deploy-secret
kufast get deploy-secret deploy -k ../tenant4.kubeconfig

#Example output:
#+-----------+------------------------------------------------------------------------+
#| ATTRIBUTE | VALUE                                                                  |
#+-----------+------------------------------------------------------------------------+
#| Name      | deploy                                                                 |
#| Namespace | tenant4-w2                                                             |
#| Data      | <your secret>                                                          |
#+-----------+------------------------------------------------------------------------+
```

After use, a secret can be deleted like this:
```bash 
#Delete Secrets
kufast delete secret secret1 -k ../tenant4.kubeconfig

#Example output:
#Secrets will be deleted! Continue? (No/yes)
#>> yes
#Complete!

#View Results
kufast list secrets -k ../tenant4.kubeconfig
#Example output:
#+---------------------+------------+-------------------------------------+--------------------------------+
#| NAME                | NAMESPACE  | TYPE                                | CREATED AT                     |
#+---------------------+------------+-------------------------------------+--------------------------------+
#| default-token-fskrg | tenant4-w2 | kubernetes.io/service-account-token | 2023-05-14 15:49:11 +0200 CEST |
#| deploy              | tenant4-w2 | kubernetes.io/dockerconfigjson      | 2023-05-14 16:09:29 +0200 CEST |
#+---------------------+------------+-------------------------------------+--------------------------------+
```

For more details, please consult [our docs](root).
### Create a New Pod (Advanced)
In the Basic pod creation we omitted a few features that are not relevant for the majority of creation 
operations. In this section, we want to show these special features.

#### Create a po with a specific execution command.
Some pods need  a specific command to function properly. You can use the `--cmd`-flag to pass a command to your 
kufast  pod as demonstrated below:
```bash
#Create pod with command. Without this command this specific image
# would fail.
kufast create pod ubuntu ubuntu --memory 256Mi --cpu 200m --storage 1Gi -k ../tenant4.kubeconfig --cmd /bin/sleep --cmd 365

#Example output:
#Complete!

#View Results
kufast list pods -k ../tenant4.kubeconfig

#Example output:
#+--------+------------+---------+-------------+
#| NAME   | NAMESPACE  | STATUS  | POD MESSAGE |
#+--------+------------+---------+-------------+
#| ubuntu | tenant4-w2 | Running |             |
#+--------+------------+---------+-------------+
```
#### Create pods from private images and with attached secrets
Some images are restricted to private use only. Furthermore, some applications might need some
passwords or other secrets by themselves, to consume webservices or access specific data.

You can specify any amount of `--secrets` flags with the creation of your pod. It should contain
the name of the secret you want to use. Please note, that the secret has to be present on the tenant-target,
wehere you want to deploy the pod. the deploy secret can be specified with the `-d` flag.
```bash
#Set up secrets, secret1 contains testtest123
kufast create deploy-secret deploy -k ../tenant4.kubeconfig --input ~/.docker/config.json
kufast create secret secret1 -k ../tenant4.kubeconfig 

#Create pod
kufast create pod parkingapi <Your private image> --memory 256Mi --cpu 300m --storage 2Gi -d deploy --secrets secret1  -k ../tenant4.kubeconfig

#Example output:
#Complete!

#Exec into the pod
kufast exec parkingapi -k ../tenant4.kubeconfig

#Get deployed secret
echo $secret1

#Example output:
#echo $secret1
#testtest123
```

#### Open Network ports to communicate with a pod
Some application may await incoming network requests. You can specify any amount of `--port`-flags during
the creation of your pod. Each specified network port can be used by the pod. You can obtain the IP address
of a pod. The following example illustrates, how to communicate with a pod. The code for the 
testimage from the example is available [here](https://github.com/Stefuniverse/parkinglotapi).
```bash
#Create pods
kufast create pod parkingapi <Your private image> --memory 256Mi --cpu 300m --storage 2Gi -d deploy --port 8000 -k ../tenant4.kubeconfig
kufast create pod ubuntu ubuntu --memory 256Mi --cpu 200m --storage 1Gi -k ../tenant4.kubeconfig --cmd /bin/sleep --cmd 365

#Exec into communication pod
kufast exec ubuntu -k ../tenant4.kubeconfig

#Get the IP Address of the parkingapi pod
kufast get pod parkingapi -k ../tenant4.kubeconfig

#Install curl to communicate with target pod
apt-get update
apt-get install curl

#Issue command
curl 10.244.80.195:8000

#Example output:
{"free":6}
```

For more details, please consult [our docs](root).


