### Issue 1: Maven Build was unsuccessful
***
* EIHub was Installed Successfully and libraries added
* Error prompted as unable to download EIHub4.1.100659 from nvussjcrepo and ussjcsrv7002

🔢 **Impact:** Build was unsuccessful

💯 **Diagnosis:** Both the hosts(nvussjcrepo and ussjcsrv7002) are in Rockwell network connection and the issue might be due to your machine doesn't connect with Rockwell network 

👍 **Resolution:** Ensure you connect your machine with Rockwell network and try to build again 
### How to connect your machine with Rockwell network 
1. Go to Global Protect from your machine and click on connect 

![image](https://user-images.githubusercontent.com/101785012/165544437-e4602787-cc3b-430c-80b4-ffcf99cffd94.png)

2. Enter Your machine User and Password 
3. Enter Microsoft Verification code sent to your Mobile

![image](https://user-images.githubusercontent.com/101785012/165544746-1b16d554-3fb1-4e0b-a6c0-c460300c0210.png)

4. Now you are connected Rockwell Global protect network 
5. Confirm by pining the above two hosts via cmd prompt 

![image](https://user-images.githubusercontent.com/101785012/165545104-ed99969f-9929-4373-ade0-3fe345a28828.png)


### Issue 2: Maven Build was unsuccessful after downloading 
***
* #Issue 1 resolved 
* JDK dependency error prompted 

🔢 **Impact:** Build was unsuccessful

💯 **Diagnosis:** Make sure JDK was selected as Java preferences (Windows - Preferences - Java - Installed JREs) 

![image](https://user-images.githubusercontent.com/101785012/165548715-8a0f8a86-8d86-43e1-9ebf-e64b9bd4c383.png)

