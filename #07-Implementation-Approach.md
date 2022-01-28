_this document is in draft_
 
# Document comments and progress
## Milestone completion

## IT Support Model and Training

# Introduction
## Background
The approach laid out below deals with uplifting Citrix to the latest Cloud version from the 7x series.

e.g. Test Version: 7.15

e.g. UAT Version: 7.6

Options can be evaluated by your Citrix SME and the agreed option among stakeholders was to deliver the Cloud version of the Citrix Platform: Citrix Virtual Apps and Desktops.

There are multiple options that may be chosen

[option 1] provisioning new middle-man infrastructure that securely connects your internal Citrix Infrastructure with Citrix Cloud.

* Cloud Connectors x2 [Latest Windows Preferred]
* Keep existing StoreFront Servers x2
* In the 'Manage Delivery Controllers' option within StoreFront, add the FQDN of your host <hostname.domain.com>
## Implementation Objectives
Document Objective
The objective of this document is to describe how the Project Working Group will execute on the technical implementation of the project deliverable(s) from development stage through to production.
Wider Project Objective
Bring the Citrix Platform into an appropriate (supportable AND maintanable) state.
## In Scope
The Project Working Group has agreed these deliverables:
New infrastructure to host Citrix Applications with Windows 2016
New infrastructure to connect to the Cloud Service with Windows 2016
Improved supportability via comprehensive documentation
Basic Application Launches to confirm no blockers would stop users accessing apps in the new Cloud service
Test Versions Support to install applications for test teams. The following applications are included:
List applications
Note: Test Versions can be engaged to help or support with other Applications through BAU
## Out of Scope
## Communication Schedule
A Project Update will be released regularly*
Milestone Updates will be released regularly*

The Project Manager is responsible for tracking progress against the above.

# Key Rationale Items
This section provides a list of items explaining the rationale behind major decisions taken during the project:

 

# Implementation Schedule
2022

January Patch Tuesday	12th	13th	14th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task
	

February Patch Tuesday	8th	9th	10th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task
	
	
March Patch Tuesday	9th	10th	11th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task

	

April Patch Tuesday	13th	14th	15th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task
	



May Patch Tuesday	11th	12th	13th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task



June Patch Tuesday	15th	16th	17th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task


July Patch Tuesday	10th	11th	12th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task


August Patch Tuesday	13th	14th	15th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task


September Patch Tuesday	14th	15th	16th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task
 
October	Patch Tuesday 		12th	13th	14th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task

 
November Patch Tuesday	9th	10th	11th

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task

 
December

* dd/mm/yy task

* dd/mm/yy task

* dd/mm/yy task

# Product/System Overview
## System Changes – Hybrid (Interim) Solution

Replace Back-End Infrastructure with the Cloud Service

•	This is addressed by implementing new “connector” servers that are able to run the required Citrix services via the Cloud Solution

Upgrade Servers that host the Portals (StoreFront Servers)

•	Upgrade to atleast 1912 CU3

•	This allows us to run the existing On-Premise site AND the Cloud Service in parallel to allow for a smooth migration with minimal disruption to normal services

Up to date Citrix Infrastructure

•	Windows Server 2016 as the standard level for the Windows Operating System

•	Latest versions of the supported Citrix Software

Up to date Citrix Processes

•	Deliver a Standard Operating Procedure detailing the new process for Quarterly Citrix Agent Upgrades

Decommission On-Premise Citrix Infrastructure

•	Decommission at a point in time when the Cloud Solution is identified as operational, supportable and maintainable by the IT Support Team.

## System Changes – Introduction of the Cloud URLs

Title

•	Detail

•	Detail



## Impacts of Changes to Customers

•	New links to access the new Cloud URLs [not required if you continue to use internal StoreFront Servers

•	Detail

•	The Quarterly Upgrades will require short periods of downtime during business hours.
# Implementation Objectives
## Addressing Existing Risks

•	Risks for BAU and Projects using an unsupported On-Premise Platform

•	Decrease the time spent troubleshooting
•	Remove the associated overhead of On-Premise Infrastructure

•	Improving the Citrix Support Lifecycle
•	Simplify the user groups system

The Test Versions Team will look to rationalise and simplify the list of user groups that provide access to internal Test resources via Citrix.
The following structure will be used to triage Citrix incidents within the Team:
  



 

 
# Implementation Approach 

The Technical Deliverables of this Project should follow the standard process for submitting Change requests *where possible


*Note: The major risks to the operational/supportable state of the platform are highlighted below
Loss of key Citrix resource at critical periods

The problem / risk: 
If key Citrix expertise is lost, the threat to the platform being delivered in an operational/supported state could be compromised by technical issues
Requirement: 
The requirement is to deploy test applications into a supported platform. 
This risk is part of a technical requirement to maintain support SLA’s equal to 24 hours – 2 work weeks
Platform name: Citrix Virtual Apps and Desktops (Citrix Cloud)
Significance: 
This is the only current  solution that currently fulfils the above requirement

## Technical Constraints
Due to the configuration of the internal systems, there must be some communication with a service. This communication allows a critical Citrix process called "registration" and completes the onboarding of the infrastructure into Citrix. This brief communication establishes connections between the [internal] Citrix agents and the [external] Cloud services. 

Without this, Citrix resources will fail to work indefinitely.
This does not equate to or contribute to the detriment of sound security principles.

To mitigate against this, a simple check is possible within Active Directory to confirm that port 3268 can communicate with the all the Citrix Clients

In the event there is a firewall involved

• We have open port 3268 to communicate

• Run the following command in cmd prompt (as administrator)

netstat -a -n

• In the Citrix admin portal, this gives us the desired result
 

# Back Out
The possibility of a back-out plan is complex with authorisation at multiple layers to allow a different technical approach to be actioned.
# Endorsement

The Implementation Plan is endorsed on behalf of the Project’s Technical Working Group



...............................................................         ......................................
Project Owner				Date
					
................................................................        .......................................
Project Manager	(Name)			Date
							
