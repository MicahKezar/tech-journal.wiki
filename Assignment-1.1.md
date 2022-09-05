## Question 1:
****Review section 1.5.2 (a-i) Conducting the Pen Test.  
****What is the focus and intent of these steps?  What seems to be the priorities? 
 
The focus of these steps are to develop communication between the company and the pentesters. The Introductory Briefing, The Executive In-Briefing, and the Review of IT Policies all cover this very well. 
The main priorities I see listed multiple times is “plan and schedule.” It is very crucial to coordinate with all appropriate parties instead of jumping in and having everyone else play catchup. One of the other priorities I saw is documenting and analyzing findings. It’s important to make sure you present your audit in a way both IT professionals and business executives can understand. 

## Question 2:
****Review Appendix A. - Penetration Test Plan
****How does this Plan relate to the Attack Methodology we covered in class? How does it correspond to the Course Syllabus?
 
The Nasa plan is very similar to the attack methodology we covered. In class, we talked about Reconnaissance, Probing, and Exploiting as our steps. Nasa's plan is slightly different, but still holds key values. The first step is Planning and Enumeration. This is essentially the planning stage that isn’t really brought up in our class methodology, but still exists. Next is the Vulnerability Analysis. This is identical to the Reconnaissance & Probing steps. The last step is Penetration Testing, which is also identical to our final Exploiting step in our methodology.

## Question 3:
****Review Appendix B. Rules to be Followed
****Identify 2 rules that may limit the testers from fully identifying all potential vulnerabilities. Briefly explain why NASA requires these limitations.
“Prior to connecting to the NASA network, all non-NASA computer equipment used to perform the internal assessment will be running anti-virus software with the latest updated signature files.”
This rule could potentially be an issue as anti-virus software commonly has interference issues with pentesting tools. This might not allow for pentesters to go as far as they would like as the antivirus won't let them. 

“A full network scan will not be performed. A targeted network scan will be completed and limited to the subnets and targeted hosts, so as to control and further minimize load on the network infrastructure. Configurations of the boundary/edged routers at the points of interface of these systems with the rest of the NASA network will be checked, however. [Third party) will refrain from any denial-of-service attempts.”
While full network scans are somewhat heavy on network infrastructure, they still allow for a complete audit of the entire network to check for vulnerabilities. If you can’t do a full network scan, this limits testers from fully identifying all potential vulnerabilities. 

 
## Question 4: Optional
****What is War Dialing?
War Dialing is mass calling phone numbers in an area code. The objective is to search for computers, fax machines, modems, and other phone tied computer systems. During the wardial, if the phone rings only once, chances are it's a computer. If it rings twice, the modem hangs up and moves on to the next number. If a modem or fax machine answers, a note is made. 
