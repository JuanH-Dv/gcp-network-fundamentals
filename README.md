# Get Started with Virtual Private Cloud Networking and Compute Engine

![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![VPC](https://img.shields.io/badge/Virtual%20Private%20Cloud-0F9D58?style=for-the-badge&logo=googlenet&logoColor=white)
![Compute%20Engine](https://img.shields.io/badge/Compute%20Engine-F4B400?style=for-the-badge&logo=googlecomputeengine&logoColor=black)


## Overview

Project that highlights foundational cloud networking skills inside the GCP ecosystem, including VPC inspection, VM deployment, firewall configuration, and connectivity troubleshooting.. The implementation demonstrates how network design, subnet creation, and firewall rules directly affect communication between virtual machines deployed across regions.

## Objective

The objective of this project was to understand how Google Cloud networking components work together to support secure and functional communication between Compute Engine instances. The lab also explored what happens when required networking resources or firewall rules are missing, helping reinforce core troubleshooting and validation skills.

## Business Use Case

A company operating distributed internal services across multiple regions may need virtual machines to communicate securely for administration, monitoring, batch processing, or service-to-service traffic. In that scenario, cloud engineers must design VPC connectivity, apply the correct firewall rules, and validate reachability so internal systems remain available without overexposing access to the public internet.

This project reflects that type of operational responsibility by simulating a network deployment where connectivity succeeds only when the correct VPC and firewall configuration is in place.

## Implementation Summary

### 1. Reviewed the default environment

The project started with an inspection of the default VPC network to understand the existing subnets, routes, and ingress firewall rules already available in the environment.

<p align="center">
  <img src="https://i.gyazo.com/dd1c0465738f57eedec10399bd8ae18b.png">
  <br>
  Default VPC
</p>

### 2. Removed the default VPC

The default network was deleted to validate that Compute Engine requires an available VPC network before new VM resources can be created. This step reinforced the dependency between compute deployment and networking configuration in GCP.

### 3. Built a new VPC foundation

A new auto-mode VPC called `mynetwork` was created. Because it was configured in auto mode, Google Cloud automatically created one subnet per region, simplifying the setup for distributed VM deployment.

<p align="center">
  <img src="https://i.gyazo.com/79c3e2306062c164b0007f536e95877d.png">
  <br>
  New VPC Deployment 
</p>

### 4. Deployed virtual machines

Two virtual machines were provisioned: `mynet-us-vm` in one region and `mynet-r2-vm` in another region. This setup made it possible to test connectivity across regions within the same VPC network.

<p align="center">
  <img src="https://i.gyazo.com/1eeb3aebe496e3612a459d7c0b3daa0b.png">
  <br>
  Instance Deployment 
</p>

### 5. Applied and tested firewall rules

Firewall rules were used to allow specific traffic types such as SSH and ICMP. Connectivity tests were then performed using both internal and external IP addresses to confirm that the rules behaved as expected.

### 6. Simulated network access failures

Individual firewall rules were removed one at a time to verify the exact traffic each rule controlled. This created a realistic troubleshooting scenario and demonstrated how targeted rule changes can immediately affect VM reachability.

## Validations

The following validations were performed during the project:

- Verified that a VM could not be created after deleting the only available VPC network.
- Confirmed SSH connectivity worked when the SSH firewall rule was present.
- Confirmed ICMP traffic worked when the ICMP firewall rule was present.
- Confirmed internal VM communication worked when the custom internal traffic rule was present.

<p align="center">
  <img src="https://i.gyazo.com/241b6f52ac5761bfc431120127173137.png">
  <br>
  Traffic testing
</p>

- Observed failed external ping tests after deleting the ICMP firewall rule.
- Observed failed internal ping tests after deleting the custom internal traffic rule.
- Observed failed SSH access after deleting the SSH firewall rule.

## Takeaways

- Google Cloud VPC networks are global, while subnets are regional, which differs from AWS VPC design and is an important architectural distinction.
- Compute Engine instances depend on available network configuration, so VPC readiness is a prerequisite for deployment.
- Firewall rules directly control reachability, and each rule can be validated through focused traffic testing such as SSH or ICMP.
- Cross-region VM communication inside the same VPC can work as expected when routing and firewall policies are properly configured.


