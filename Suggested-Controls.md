
# Suggested BloSS🌻M 800-53 Controls
(Suggested and Specified by James Younger)

[NIST 800-52 Rev5 PDF](chrome-extension://efaidnbmnnnibpcajpcglclefindmkaj/https://csrc.nist.gov/CSRC/media/Projects/risk-management/800-53%20Downloads/800-53r5/SP_800-53_v5_1-derived-OSCAL.pdf)

1. ### AC-2 Account Management
	- [AC-2 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/ac/ac-2/)
	- Proofs:

2. ### AC-3 Account Enforcement
	- [AC-3 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/ac/ac-3/)
	- Goal: Demonstrate logical access enforcement
	- Proofs:
		- Fabric-CA Query of the **users** currently Enrolled 
		- Verify that CA-certificates for these **users** are Active
		- See un-enrolled **users** and revoked CA-certs

3. ### AC-6 Least Privilege
	- [AC-6 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/ac/ac-6/)
	- Proofs:
		- Roles and privileges mapping confirmation
		- Pull all the roles
		- Pull corresponding privileges
		- Make sure the user-in-roles are not over-endowed with privileges

4. ### AC-17 Remote Access
	- [AC-17 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/ac/ac-17/)
	- Proofs:
		- URL is HTTPS
		- SSL is the only allowed protocol

5. ### AU-2 Event Logging
	- [AU-2 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/au/au-2/)
	- Proofs:
		- CloudTrail, CloudWatch are ON
		- Proof that config has all AWS logging turned ON

6. ### AU-3 Content of Audit Records?
	- [AU-3 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/au/au-3/)
	- Proofs:
		- CloudTrail, CloudWatch Logs Are Collecting:
			- All events
			- Events are mapped to Identity
			- Action timestamp 
	
7. ### IA-2 Identification and Authentication (organizational users)
	- [IA-2 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/ia/ia-2/)

8. ### RA-5 Vulnerability Monitoring and Scanning
	- [RA-5 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/ra/ra-5/)

9. ### SA-11 Developer Testing and Evaluation
	- [SA-11 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/sa/sa-11/)

10. ### SC-2 Separation of System and User Functionality
	- [SC-2 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/sc/sc-2/)

11. ### SC-5 Denial of Service
	- [SC-5 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/sc/sc-5/)

12. ### SC-7 Boundary protection
	- [SC-7 CFS Reference](https://csf.tools/reference/nist-sp-800-53/r5/sc/sc-7)
