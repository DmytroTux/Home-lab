11:35am 7Dec. Today I will search more information into DNS service, how it work and what I should know. My goal is take practice skills
because in past, I had only theory skills, I know how it work and for what we have it, but I don't have physical expirense. 
DNS (Domain Name System) - protocol what let translate IP address into letters. For example "192.168.165.40 = DomainDomain.home.arpa"
so this protocol just make our life easier. Also, sometimes DNS can work as easy firewall. So when user write name of website in browser, DNS go to  ask where it can find a IP address, and security DNS can lie. During opening, user ask to DNS "What is IP of something.com? DNS check this site, and give IP, but if this site has Add, and user open this site, DNS will get second ask "What is IP of ''...'' ", DNS check for Adds, and is it the add, DNS will lie, and sent reply like "I don't have IP of that" and Adds just can't run( It doesn't work with YouTube)
Some DNS commands: 
```bash 
nslookup "Website Domain" <Get IP adress>
nslookup "IP address" <get Domain by IP>

