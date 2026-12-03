# aws-cloudfront-gaming-cdn

**Problem Statement: Game startup ke slow loading time aur global latency ka issue.**

**Amazon CloudFront (CDN) + Amazon S3 ka use karke edge locations par content cache karna**
**Steps Followed: S3 bucket creation, Origin Access Control (OAC), aur CloudFront distribution setup ke key steps.**
**Key Learnings: Latency reduction, caching, aur global content delivery.**

*Amazon Web Services' content delivery network (CDN) that speeds up the delivery of static and dynamic web content, APIs, and video streams through a global network of edge locations and regional edge caches*


<img width="1536" height="2475" alt="Scripted dialogue" src="https://github.com/user-attachments/assets/6a347a4c-309b-43a9-b0ca-9245b1b30f3c" />


<img width="1071" height="491" alt="cloud" src="https://github.com/user-attachments/assets/cac5c0ae-325c-4922-b46d-1fb9f92781f2" />

**Left side (Users geolocation #1 se #4): Yeh Global customers hain—yaani duniya ke alag-alag countries mein baithe players jo aapki gaming website khol rahe hain.**

**Right side (Region mein Amazon S3 aur EC2): Yeh aapke main Origin servers hain jahan asli data rakha hai:**

**Amazon S3: Static files (images, HTML, CSS, videos) ke liye.**

**EC2 instance: Dynamic content (web server) ke liye**

**STEPS**
*a) first of all we will go to aws management console and in that console we will search EC2 i.e Elastic Cloud Compute*

![S1 step](step1.png)


*b) now we will go to instance select the instance and copy the public DNS*

![step2](step2.png)

*c) now we will go to ec2 and di *

![](step3a.png)
![](step3b.png)
![](step3c.png)

*d) no we are going towards the cloudfront after that we will create an distribution by following some steps we will use free plan and move towards next*

![](step4.png)

![](step5.png)

![](step6.png)

![](step7.png)

![](step8.png)



*e) in distribution by going down towards  Specify origin we will now do some chnages to selecting as http and selecting port as 80*


![](step6.png)

*f) we will do some basic setings and will move forward*

![](step9.png)

![](step10.png)

![](step11.png)

![](step14.png)
























