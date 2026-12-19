# This is course work<img






## my coursework<img

Thsi is for documentation 


<img width="626" height="380" alt="Screenshot 2026-12-19 000432" src="https://github.com/user-attachments/assets/8148a115-0a28-4b3c-80c8-1df276bcd8ea" />






<img width="607" height="353" alt="image" src="https://github.com/user-attachments/assets/e5f1a0f0-52de-4b54-a31e-1ab999959d27" />

<img width="940" height="469" alt="image" src="https://github.com/user-attachments/assets/0c119e0a-3aa8-47fa-88d9-04960a6ec2ba" />


<img width="714" height="216" alt="image" src="https://github.com/user-attachments/assets/086ae166-eed1-49c3-a272-1bd45ca22591" />
<img width="575" height="201" alt="image" src="https://github.com/user-attachments/assets/849d8515-5a93-41f9-be60-6070f294cc5d" />
<img width="940" height="247" alt="image" src="https://github.com/user-attachments/assets/16af8616-ad4f-47c3-bb9f-be6a6d0fc8d7" />

<img width="940" height="605" alt="image" src="https://github.com/user-attachments/assets/bfeb0761-1d2f-4455-9202-dc008a8c2919" />


<img width="1017" height="451" alt="image" src="https://github.com/user-attachments/assets/f976bef6-8688-463e-94c0-b1dbba532a02" />
<img width="975" height="476" alt="image" src="https://github.com/user-attachments/assets/978f496e-db47-4942-9079-32128abf7d4c" />

<img width="1081" height="829" alt="image" src="https://github.com/user-attachments/assets/e58d65e4-7ccb-4de2-a886-720321633941" />

<img width="940" height="631" alt="image" src="https://github.com/user-attachments/assets/c7fcc3f8-1e50-4525-995c-b2ff1341f601" />


<img width="769" height="560" alt="image" src="https://github.com/user-attachments/assets/0fb248e7-7ab9-4745-88ae-3cb193982539" />

<img width="779" height="585" alt="image" src="https://github.com/user-attachments/assets/d2af16bc-8974-47c6-a28b-712dd85b21dd" />

<img width="940" height="412" alt="image" src="https://github.com/user-attachments/assets/86f3e9ba-fedd-4296-92ed-cf7a50b28369" />

<img width="709" height="326" alt="image" src="https://github.com/user-attachments/assets/8c6cacdf-64eb-4d7d-9600-0899b0509fdf" />

<img width="804" height="569" alt="image" src="https://github.com/user-attachments/assets/a399988f-1841-49d7-bd50-f00559e8a531" />

<img width="432" height="312" alt="Picture1" src="https://github.com/user-attachments/assets/693bf94f-bee9-49d9-b706-e1866fdbf021" />

<img width="432" height="289" alt="Picture2" src="https://github.com/user-attachments/assets/25fc8180-049b-43ee-995e-dc6e7dbabc5d" />

<img width="432" height="387" alt="Picture3" src="https://github.com/user-attachments/assets/1f760543-5a0d-4b51-bd79-e8a2238ecdcd" />





CSN09112 2026-7 TR1 002 - Network Security and Cryptography



		Abdiasis Ugase| 40846894| 18/12/2026



 Contents
1.	Research	4
1.1	Botnet	4
1.2	Botnet analysis methods	4
1.3	Network traffic analysis	5
1.4	IDS detector: Snort IDS	5
1.5 	Conclusion	6
2.	Botnet Analysis	6
3.	IDS Detector	9
4. Reference list	11



















List of Figures
Figure 1- Botmaster & controller	4
Figure 2- TPC filter	7
Figure 3- TPC Wireshark	8
Figure 4- TPC stream	8
Figure 5- Output	9
Figure 6- TPC stream (1)	9
Figure 7- TPC stream (2)	10
Figure 8 snort rules 1	10
Figure 9 snort rules 2	11
Figure 10 alert ids 1	11



















1.	Research
1.1	Botnet 
A bot is a software program that performs an automated task; however, this can be used in a helpful or a harmful way. According to (Muhammad, Ismail and Hassan, 2024) , a botnet is considered one of the most direct malicious threats in today's cyberattacks. They have also stated it is considered a difficult issue to detect and handle as the Internet of Things (IoT) keeps evolving due to the emergence of AI, smart devices, etc.   (Wainwright and Kettani, 2019) explains that botnets are thousands of connected devices that run small bots or scripts that are controlled by a big master single machine called a botmaster that exists in a command-and-control channel where it communicates/ executes as shown in figure 1. Therefore, bot agents can receive instructions from a controller and execute remotely.

 
Figure 1- Botmaster & controller

1.2	Botnet analysis methods 
There are methods to analyse the botnet. (Damodaran et al., 2017) stated that there are 3 methods to detect: static, dynamic and hybrid. The authors explained that the static approach examines the bot without executing it, and the dynamic approach investigates the behaviour during execution. However,  (Damodaran et al., 2017) found in their research that dynamic analysis provides better detection in research.  Also,(Andronache, Vulpe and Burileanu, 2025) confirmed in their experiment that a dynamic method creates more understanding of the process and network communication. They have also, stated combing both methods can detect malware, bots. 

1.3	Network traffic analysis
In this experiment, we have used Wireshark to identify the communication between the bot and the controller.  Wireshark is an open-source tool that can capture, examine, and monitor network traffic. This includes incoming and outgoing traffic; it allows experts to investigate communications and identify suspicious activities. (Wireshark, no date). 
(Padhiar and Patel, 2023) stated  Wireshark enables detailed analysis of botnet network traffic, helping researchers investigate command-and-control (C2) communications and evaluate the effectiveness of detection rules. Moreover, studies on packet analysis highlight that Wireshark allows researchers to analyse network communications, in-cluding Ethernet frames, IP packets, TCP connections and application-layer messag-es(Putra, Ahmad and Hostiadi, 2024)

Wireshark has disadvantages and advantages. (Sikos, 2020) mentioned packet analysis is an important part of network forensics because it helps investigators look at network traffic and find suspicious activity, such as malware or unauthorised access. Wireshark is a useful tool for this because it allows users to view and examine network packets to understand what is happening. (Tripathy and Behera, 2024) agreed, as they have ex-plained how Wireshark and Snort IDS can be used together to improve network security. Wireshark is used to examine network traffic, while Snort helps identify attacks using both tools.  Wireshark has a limitation as (Kumar, 2026) argued encrypted traffic can lose packets and locations, which affects the accuracy of network analysis and cannot capture the complete picture of suspicious behaviour. 

1.4	IDS detector: Snort IDS
Snort is an open-source IDS that is used to monitor and detect network traffic malicious activities.  One of Snort’s key benefits is its ability to monitor network traffic in real time and issue alerts whenever suspicious activity matches known attack signatures(Snort, no date). However, (Scarfone and Mell, 2007) argued, it is important to properly configure and regularly maintain intrusion detection systems. Incorrect settings can cause false alarms when normal network traffic is mistaken for a threat. Also, they said adding new or unknown attacks may go undetected if they do not match existing detection rules. In this experiment, we have used Snort to trace any alert from TPC within the given TPC ports between 5000-5010.

1.5 	Conclusion 
In conclusion, botnets are a significant cybersecurity threat because they allow compromised devices to be controlled remotely through a command-and-control (C2) channel. This work has explored botnet analysis methods and the importance of dynamic analysis in understanding malicious behaviour. Furthermore, the experiment used Wireshark to capture and analyse network traffic and Snort IDS to detect suspicious TCP communications within ports 5000–5010. Overall, combining both tools helps identify potential botnet activity and provides a better understanding of network communication. However, their limitations, such as encrypted traffic and false alerts, should also be considered.

2.	Botnet Analysis
1.	Here is the filtered TPC tcp.port == 5002 shows the botnet and controller communicating. And all the other ports in figure 2 
 

Figure 2- TPC filter
 
Figure 3- TPC Wireshark

2.	Follow TPC stream here below is the output as shown in figure 3.  And the output message 

 
Figure 4- TPC stream
3.	Another output shows the message below as shown in Figure 4 
 
Figure 5- Output
4.	Another TPC stream as show below in figure 5, and 6. 

`











3.	IDS Detector
1.	Here are the Snort rules shown below in figures 8, 9 .

























2.	Alert ID’s as shown in below figure 10 














4. Reference list 
Andronache, M.-M., Vulpe, A. and Burileanu, C. (2025) ‘Integrated Analysis of Malicious Software: Insights from Static and Dynamic Perspectives’, Journal of Cybersecurity and Privacy, 5(4), p. 98. Available at: https://doi.org/10.3390/jcp5040098.
Damodaran, A. et al. (2017) ‘A Comparison of Static, Dynamic, and Hybrid Analysis for Malware Detection’, Journal of Computer Virology and Hacking Techniques, 13(1), pp. 1–12. Available at: https://doi.org/10.1007/s11416-015-0261-z.
Kumar, D. (2026) ‘NETWORK TRAFFIC ANALYSIS AND PERFORMANCE EVALUATION USING WIRESHARK: A REVIEW’.
Muhammad, R., Ismail, S.A. and Hassan, N.H. (2024) ‘Botnet Detection and Incident Response in Security Operation Center (SOC): A Proposed Framework’, International Journal of Advanced Computer Science and Applications (IJACSA), 15(3). Available at: https://doi.org/10.14569/IJACSA.2024.0150389.
Padhiar, S. and Patel, R. (2023) ‘Behaviour based botnet detection with traffic analysis and flow intervals at the host level’, Indonesian Journal of Electrical Engineering and Computer Science, 31(1), pp. 350–358. Available at: https://doi.org/10.11591/ijeecs.v31.i1.pp350-358.
Putra, M.A.R., Ahmad, T. and Hostiadi, D.P. (2024) ‘B-CAT: a model for detecting botnet attacks using deep attack behavior analysis on network traffic flows’, Journal of Big Data, 11(1), p. 49. Available at: https://doi.org/10.1186/s40537-024-00900-1.
Scarfone, K. and Mell, P. (2007) Guide to Intrusion Detection and Prevention Systems (IDPS). NIST Special Publication (SP) 800-94. National Institute of Standards and Technology. Available at: https://doi.org/10.6028/NIST.SP.800-94.
Sikos, L. (2020) ‘Packet analysis for network forensics: A comprehensive survey’, Forensic Science International: Digital Investigation [in press]. Available at: https://doi.org/10.1016/j.fsidi.2019.200892.
Snort (no date). Available at: https://www.snort.org/faq/what-is-snort (Accessed: 18 December 2026).
Tripathy, S.S. and Behera, B. (2024) ‘Evaluation of Future Perspectives on Snort and Wireshark as Tools and Techniques for Intrusion Detection System’ [Preprint]. Rochester, NY: Social Science Research Network. Available at: https://doi.org/10.2139/ssrn.5048278.
Wainwright, P. and Kettani, H. (2019) ‘An Analysis of Botnet Models’, Proceedings of the 2019 3rd International Conference on Compute and Data Analysis. New York, NY, USA: Association for Computing Machinery (ICCDA ’19), pp. 116–121. Available at: https://doi.org/10.1145/3314545.3314562.
Wireshark (no date). Available at: https://www.wireshark.org/docs/wsug_html_chunked/ChapterIntroduction.html (Accessed: 18 December 2026).

