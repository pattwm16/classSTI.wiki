# PHI
When we're dealing with protected health information (PHI) there are a number of restrictions that apply. Firstly, there are 18 'identifiers' that classify PHI as PHI. These are:

1. Names (Full or last name and initial)
2. All geographical identifiers smaller than a state, except for the initial three digits of a zip code if, according to the current publicly available data from the U.S. Bureau of the Census: the geographic unit formed by combining all zip codes with the same three initial digits contains more than 20,000 people; and the initial three digits of a zip code for all such geographic units containing 20,000 or fewer people is changed to 000
3. Dates (other than year) directly related to an individual
4. Phone Numbers
5. Fax numbers
6. Email addresses
7. Social Security numbers
8. Medical record numbers
9. Health insurance beneficiary numbers
10. Account numbers
11. Certificate/license numbers
12. Vehicle identifiers (including serial numbers and license plate numbers)
13. Device identifiers and serial numbers;
14. Web Uniform Resource Locators (URLs)
15. Internet Protocol (IP) address numbers
16. Biometric identifiers, including finger, retinal and voice prints
17. Full face photographic images and any comparable images
18. Any other unique identifying number, characteristic, or code except the unique code assigned by the investigator to code the data

Our initial data source from the Rhode Island STD clinic did not originally contain some of these identifiers; however, it did contain a visit date feature. This visit date feature was converted to a season, but we still decided to work with this dataset within a secure environment.

# URSA Stronghold

Brown offers a variety of resources for research computing called [Unified Research data Sharing and Access](https://www.brown.edu/initiatives/translational-research/biomedical-informatics-services) (URSA) Initiative. The overall goal of the URSA Initiative is to make data accessible and usable for research purposes by the Advance-CTR community through the establishment of shared technical infrastructure and common processes.  For sensitive data, URSA utilizes the Stronghold server system at Brown (“URSA Stronghold”), which offers a secure computing environment for storing and analyzing data. In addition to this secure environment, the Stronghold server system allows for some distributed computing and long-running processes that would not be feasible on a shared work computer.

## Getting into Stronghold

As Stronghold is a server system, interacting with data on the server requires remote access. The only allowed remote interaction is through [FastX](https://cs.brown.edu/about/system/connecting/fastx/).

FastX displays a remote Linux desktops over Internet connections. It is an easy-to-use client-served based X11 emulator, that allows a connection to a remote Linux server using any browser (Firefox, Chrome, Internet Explorer or Safari). Additionally, FastX connections are persistent, you can reconnect to your session after a network failure or unplanned reboot of your workstation. Users can also suspend their sessions, disconnect their PC and resume the session at a later time from any device.

## Getting Code into Stronghold

Stronghold has the ability to pull from a GitHub repository (i.e this repository) to allow code into the system. Unfortunately, it does not allow code to be exported out of the secure environment. 

As coding over a FastX session is somewhat laggy and unsatisfying (and any code entered directly into Stronghold is permanently there), a different workflow is indicated.

## Stronghold Workflow

Data will be permanently on Stronghold. However, since code can be imported alterations can be made locally, pushed to the GitHub repo, and then run within the secure environment. This workflow will allow for security with the data set, work to be done at different locales (not directly at a Lifespan computer), use of preferred text editors, and ease of incorporating code from external sources.