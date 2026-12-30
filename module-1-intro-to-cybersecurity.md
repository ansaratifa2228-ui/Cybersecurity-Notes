# Module 1: Introduction to Cybersecurity

## Offensive Security Intro
- What it is: Offensive Security is basically pretending to be like a hacker to the systems and find weaknesses in our system 
              through which the system can get attacked/hacked (with permission, before real hackers)
- What I did: Found a hidden admin page (bank transfer) on fakebank(practise site) & used it
              to deposite money
- Key words: offensive security, ethical hacking, terminal, dirb, hidden pages, admin portal


## What I learned overall
1. Hiding a page does not secure it. Admin pages need a login and permission checks.
2. Attackers can find hidden pages with simple tools, so websites must control who can access them.


### Lab 1
- Task: Find a weakness i.e. a hidden page in Fake Banking application.
- Tool or command: dirb (dirbuster)
- Steps:
  1. Ran 'dirb' cmd to find the hidden pages
  2. Opened the hidden page in the browser & saw the admin portal
  3. Deposited $2000 into the acct 8881 & balance became positive
     
