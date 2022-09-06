# Activity 2.1 Host Discovery

## Deliverable 1
**Provide a screenshot similar to the one below that shows 1 outbound ping and the captured request and reply.**

![image4](https://user-images.githubusercontent.com/71364527/188685368-9a19d821-bd7a-471a-bbcf-e9d68a686c8c.png)


## Deliverable 2
**Collaborate with your teammates from Module 1 to write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.**

### Code:
```bash
for i in {1..254} ;do (ping 10.0.5.$i -c 1 -w 5 >/dev/null && echo "10.0.5.$i" &) ;done >> sweep.txt
```
### Results:
![image6](https://user-images.githubusercontent.com/71364527/188685512-23979767-4376-4b49-9fc3-edcc0aec498f.png)

![image1](https://user-images.githubusercontent.com/71364527/188685530-eb180303-5511-453e-a3bd-3e63baa3ee4a.png)

![image3](https://user-images.githubusercontent.com/71364527/188685556-52cb37f0-8ae8-41e3-80bd-af83d6bbb68a.png)


## Deliverable 3
**Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages.  Provide a screenshot similar to the one below.**

### Code:
```bash
sudo fping -s -a -g 10.0.5.1 10.0.5.50 -r 1 >> sweep2.txt
```

### Results:
![image2](https://user-images.githubusercontent.com/71364527/188685804-d466e451-ac2b-4013-80c4-4464a9d6e7e6.png)

## Deliverable 4
**Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  3xecute nmap with this exercise.  Capture traffic on wg0 using Wireshark.  Provide a screenshot of your wireshark output.**  

![image5](https://user-images.githubusercontent.com/71364527/188685839-a76db094-575c-4fd0-9e25-937a5320c67e.png)


## Deliverable 5
**Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?**

The protocols used were TCP and ICMP. Common ports used were 39750 and 80, with one set of ports being 40628 and 443. This form of pinging contains a lot more information than just the ping and fping commands. 

## Deliverable 6
**Write a bash one liner or script that conducts an nmap -sn scan of 10.0.5.2-50 and outputs the list of ip addresses to sweep.txt similarly to the code written for ping and fping.  Take a screenshot that shows the execution and output.**

### Code: 
```bash
sudo nmap -n -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' >> sweep3.txt
```

### Results:
![image7](https://user-images.githubusercontent.com/71364527/188685877-c84ddaaa-a324-4ba0-bc7c-558fc45e29a0.png)

## Reflections
Luckily, I didn't run into too many issues. I was able to google separate bash related questions, and combine code I found to achieve my end result. For example, I found a segment of code to scan for only live IP's, and then I found out how to append my results to a .txt file. 
