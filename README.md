PRACTICAL: 1
Forensic imaging and analysis tool designed to acquire, create forensic images, and
perform detailed analysis using FTK imager tool.

Aim: To create a forensically sound image file of a storage device using FTK Imager while
ensuring data integrity for digital forensic investigation.

System Prerequisites
• Computer system with Windows Operating System
• FTK Imager installed on the system
• Minimum 4 GB RAM (8 GB recommended)
• Sufficient free disk space to store the forensic image file
• Administrator privileges on the system

Tools Required
• FTK Imager
• External storage device (to store the image file)

About FTK (Forensic Toolkit)
FTK (Forensic Toolkit) is a comprehensive digital forensic software developed by
AccessData. It is widely used by forensic investigators to acquire, analyze, and report
digital evidence from various storage media. FTK supports in-depth analysis of file
systems, deleted files, system artifacts, and metadata while ensuring evidence integrity.
FTK works closely with FTK Imager, which is used for forensic acquisition. The acquired
image files are then processed and analyzed in FTK for investigation purposes. The tool
provides advanced features such as keyword searching, data carving, registry analysis,
email analysis, and bookmarking of evidence, making it suitable for professional and
academic forensic investigations.
FTK is commonly used in cyber crime investigations, incident response, corporate
investigations, and academic digital forensics laboratories.

Procedure: (ATTACH SCREENSHOTS ALONG WITH EACH STEP)
1. Open FTK Imager with administrator privileges.
2. Click on File → Create Disk Image.
3. Select the source type (Physical Drive / Logical Drive / Image File / Folder contents).
4. Choose the required drive or partition and click Next.
5. Select the image format such as RAW (dd) or E01.
6. Enter case details including case number, evidence number, examiner name, and
description.
7. Select the destination path to save the image file.
8. Configure image fragmentation size if required.
9. Enable hash calculation (MD5/SHA1/SHA256).
10. Click Start to begin the imaging process.
11. Wait until the image acquisition is completed.
12. Verify that the generated hash values match.

Observation:
• Forensic image file was successfully created
• Hash values before and after imaging were identical
• Data integrity was preserved

Conclusion:
FTK Imager was successfully used to create a forensic image file of a storage device. The
matching hash values confirm the integrity and authenticity of the acquired evidence,
making it suitable for further forensic analysis.



PRACTICAL: 2
Using Forensic Tool: Autopsy.

Aim
To demonstrate the recovery of deleted files using the Autopsy Digital Forensics Tool by
creating a forensic image with FTK Imager, deleting selected files, and analyzing the image in
Autopsy.

System Prerequisites
• Computer system with Windows Operating System
• FTK Imager installed on the system
• Autopsy installed on the system
• Minimum 4 GB RAM (8 GB recommended)
• Sufficient free disk space to store image and case files
• Administrator privileges on the system

Tools Required
• FTK Imager
• Autopsy Digital Forensics Tool
• External storage device or test folder
• Sample test files (documents, images, text files, etc.)

About Autopsy
Autopsy is an open-source digital forensics platform used for analyzing disk images and
recovering digital evidence. It provides a graphical interface for The Sleuth Kit and allows
investigators to examine file systems, recover deleted files, analyze metadata, and generate
forensic reports. Autopsy is widely used in academic laboratories and professional
investigations for post-acquisition forensic analysis.

Procedure (Attach Screenshots for Each Step)
Step 1: Create Test Files
1. Create a folder on the system (e.g., Test_Evidence).
2. Add five test files of different types (e.g., .txt, .pdf, .jpg, .docx, .png).
Step 2: Create Forensic Image Using FTK Imager
3. Open FTK Imager with administrator privileges.
4. Click File → Create Disk Image.
5. Select Contents of a Folder and choose the Test_Evidence folder.
6. Select the image format (RAW or E01).
7. Enter case details and choose a destination path.
8. Enable hash calculation and start imaging.
9. Wait for the image creation to complete and verify hash values.
Step 3: Delete Test Files
10. Go to the original Test_Evidence folder.
11. Delete all five test files.
12. Empty the Recycle Bin to ensure permanent deletion.
Step 4: Analyze and Recover Files Using Autopsy
13. Launch Autopsy and create a New Case.
14. Enter case name, examiner details, and select case directory.
15. Add data source → Disk Image or VM File.
16. Browse and select the forensic image created using FTK Imager.
17. Configure ingest modules (file system, deleted file recovery, hash lookup).
18. Start the analysis process.
19. Navigate to Deleted Files section.
20. Identify and recover the deleted test files.
21. Export recovered files if required.

Observation
• Forensic image successfully loaded into Autopsy
• Deleted files were identified and recovered
• File metadata and timestamps were visible

Conclusion
The experiment successfully demonstrated the recovery of deleted files using Autopsy. By
creating a forensic image with FTK Imager before deletion, evidence integrity was preserved.
Autopsy effectively analyzed the image and recovered deleted files, proving its usefulness in
digital forensic investigations.
