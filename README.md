# Task-6-Elevate-labs

🌐 AWS S3 Static Website Hosting Demo

Welcome!

This repository shows how to host a simple website on AWS S3, step by step, using only the AWS Free Tier. Whether you’re just starting your cloud journey or building a portfolio project, this guide will help you 
confidently deploy your own live web page in the cloud.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🚀 Project Summary

Goal: Deploy a basic web application (static HTML) to AWS S3 and make it publicly accessible for the world to see.

What’s included:

Full guide (with screenshots!) for each step

Sample code for index.html

Tips for debugging and best AWS practices

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📝 How I Did It

1️⃣ Built a Simple HTML Page

2️⃣ Uploaded It to S3

Logged into AWS Console and created a new S3 bucket.

Uploaded the HTML file straight from my computer.

Enabled “Static website hosting” in bucket properties.

Set index.html as the default document.

3️⃣ Configured Public Access
Modified the S3 bucket policy for public read access (carefully replacing the resource ARN with my own bucket name).

Saved and tested with the S3 “bucket website endpoint.”

4️⃣ Viewed My Website Live!
Opened the public S3 URL in my browser and saw my HTML page live.

Checked from another device to verify public access.

5️⃣ Documented Everything
Took screenshots of:

S3 settings

Bucket policy

Browser displaying the live site

Uploaded my code and screenshots to this repo.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🖼️ Screenshots

Screenshots are provided in the repo for each critical step—useful if you’re following along or troubleshooting.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

🧹 Clean Up (IMPORTANT)

After testing, I deleted the S3 bucket to avoid any future storage charges—always remember to clean up unused cloud resources!

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

💡 What I Learned

How cloud object storage works for website hosting

The basics of cloud IAM/bucket policies for public access

Steps for deploying, updating, and managing a real web project using only the AWS Free Tier

---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

📌 Try it Yourself!

Clone this repo

Edit index.html as you like

Follow the README steps to deploy your own site for free!

Every future developer’s journey starts with their first cloud app congratulations on deploying yours!
