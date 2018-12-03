# Welcome to the perceptor-skyfire wiki!

**Skyfire is a tool to perform automated testing of your Synopsys products in cluster environments.**

## Automated Jenkins Testing Python3 Script

**Description:**
This script sets up your cluster to run an instance of Skyfire and runs the Skyfire Testing Suite. 

Script's Algorithm:
1. Logs into your cluster
2. Installs a new Synopsys Operator
3. Installs an OpsSight and points it to a Hub Host (OpsSight contains an instance of Skyfire)
4. Tells Skyfire to run its test suite
5. Returns the Summary of the Skyfire Testing Suite results

**Conditions:**
* An oc client in your path
* A running Hub instance
* Python Modules: kubernetes, requests

**Running the Script:**
```
python3 jenkins-script.py <hub_host> <cluster_ip:port> <cluster_username> <cluster_password>
```

