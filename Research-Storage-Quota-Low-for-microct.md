# Research Storage Quota Low for MicroCT

## Jason's Response:
Hi Ye, good observation. The answer is twofold. First, we replicate all research data between two sites. So, 6TiB of data is stored on two different storage systems, consuming a total of 12TiB of storage. You can use `--apparent-size` to see the true size (e.g., `du -sh --apparent-size Yang\ Lab/`). 

Second, Linux uses Tebibytes (TiB), while the disk usage report we generate uses Terabytes (TB).

---

## Email Correspondence

**Hello Jason,**

Thank you so much for your help. I understand everything now, and it makes sense.  
I have one more question regarding storage. When I check the storage of a folder using the command line, I get the following result:
```
[ye.liu@submit002 microct]$ du -sh Yang\ Lab/ 12T Yang Lab/
```
This shows 12TB of usage. However, when I check the storage on the following link:  
[Disk Usage Report](https://disk-usage.aws.vai.org/?id=b9c19fe7f22671de69bee833e6cc96bf-instruments_microct)  
It shows only 6.59TB of usage. Could you help me understand why there is such a discrepancy between the two measurements?

Thanks again for your time.  

Best,  
Ye

---

**Hi Ye, I have responded to your questions inline below:**

**Does the dashboard display only the quota percentage?**  
If you click on the MicroCT name, it will take you to a page showing the total quota amount.

**How can I find the total storage quota?**  
[Here is the link to view the storage quota for MicroCT.](http://hpc-dashboard.aws.vai.org/storagedetails.html?lab=MICROCT)

**Does the link on the dashboard specifically refer to /varidata/research/instruments/microct?**  
Yes. We do have an additional link that you can use to drill down through the MicroCT folder to see where the data is concentrated. [Here is the link.](https://disk-usage.aws.vai.org/?id=b9c19fe7f22671de69bee833e6cc96bf-instruments_microct)

**Regarding your question about smb://pn.vai.org/instruments_archive vs smb://pn.vai.org/instruments:**  
This is a bit more complicated. A few years ago, we had two different classes of storage: primary and secondary. These were combined during a storage refresh, and we moved the data from the "secondary" class into a subfolder of the "primary."  
So, `smb://pn.vai.org/instruments` equates to `/varidata/research/instruments/microct` on the HPC, and `smb://pn.vai.org/instruments_archive` equates to `/varidata/research/instruments/microct/secondary`.

Hopefully, this makes sense. Let me know if you have any more questions.

Regards,  
Jason


Hi Ye, you would load the RClone module 'module load VARI/rclone' and then run 'rclone config' which should give you an interactive prompt to setup a connection to the bucket https://rclone.org/commands/rclone_config/. Then you can use rclone copy to copy the data https://rclone.org/commands/rclone_copy/. The destination will be then name that you setup for the bucket in the config followed with any specific path in the bucket you'd like (ie. rclone copy /varidata/research/instruments/microct/... yang_s3_archive:/microct/ ). 

-Jason