# Module 1: Introduction to Cybersecurity

## Offensive Security Intro
- What it is: Offensive Security is basically pretending to be like a hacker to the systems and find weaknesses
              in our system through which the system can get attacked/hacked (with permission, before real hackers)
- What I did: Found a hidden admin page (bank transfer) on fakebank(practise site) & used it
              to deposite money
- Key words: offensive security, ethical hacking, terminal, dirb, hidden pages, admin portal

### Lab 1
- Task: Find a weakness i.e. a hidden page in Fake Banking application.
- Tool or command: dirb (dirbuster)
- Steps:
  1. Ran 'dirb' cmd to find the hidden pages
  2. Opened the hidden page in the browser & saw the admin portal
  3. Deposited $2000 into the acct 8881 & balance became positive
- ## Learned
  1. Hiding a page does not secure it. Admin pages need a login and permission checks.
  2. Attackers can find hidden pages with simple tools, so websites must control who can access them.


## Defensive Security Intro
- What it is: Defensive security investigates and stop the hackers who secretly explores ways to hack a system.
- What I did: Investigated alerts and stopped a hacker who was trying to access FakeBank's admin page.
- Key words: Defensive security, alert, IP address, blocking, rate limiting.

### Lab 1
- Task: Find the page hacker was trying to gain access into & stop the hack.
- Tool or command: none
- Steps:
  1. First we block the hacker's IP address and connection.
  2. Next we Slow down how fast the admin page can get opened.
  3. Turned on the protection.
- ## Learned:
  1. Watching alerts helps catch and stop attacks early.


## Learnt overall: 
1. Offensive security finds weaknesses, with permission, so they can be fixed.
2. Defensive security detects and stops attacks.
     
