# The Data Engineering Guide

## How to use this guide

Imagine you could sit down with someone who has done this job for years and ask them, “Where do I start, and why?” This guide is meant to be that conversation, for the many people who don’t have that someone.

The aim of this guide is not to teach you SQL, Python or Airflow. Excellent courses, books and documentation already do that. What those resources rarely give you is the bigger picture: why each tool exists, what problem it solves, how working engineers actually use it, and how to tell when you have learned enough to move on. That is what this guide is meant to give you.

A few suggestions for reading it:
* **Read Parts 1 to 4 first, in order:** They are about the **why**, and everything later depends on them.
* **After that, dip into the tools as you need them:** Each tool chapter follows the same patern:
    * Why it exists
    * What it is
    * How engineers use it and 
    * How you will know you have got it.
* **Write things down:** There will be questions along the way. Answer them on paper, not in your head.
* **Come back:** A chapter that felt abstract at the start will make much more sense after you have built something.

There are no timelines in this guide because your life, your time and your starting point are different from everyone else’s. So go at your own pace, and keep going.

<details>
<summary><strong>Part 1: Why data engineering exists</strong></summary>

Let us start with a problem, and not a tool.

Imagine you work at a company that sells things online. Every time a customer browses, buys, returns or complains, data is created. The data sits in the website’s database, the payment provider system, the email tool, the support system and a dozen spreadsheets. Can you already see some of the problems? The data is scattered across several disconnected systems, and may contain mistakes.

You work as a data engineer in the data team and someone in the business has asked your team a simple question: “How much did we really earn from customers who came through last month’s campaign?” To answer this question, you would need to pull data from five places, match the same customer across all of them, fix the mistakes, and may need do all of it again next month. 

You may try to do this by hand, but it will be slow, error-prone, and would break the moment anything changes upstream.

**Data engineering exists to solve this**. Data engineers build the systems that collect data from where it’s created, move it, clean it, organise it and deliver it to the people and programs that need it, reliably and repeatedly, without someone doing it manually.

It will help you to see some of the consumers who depends on that work:
* **Data Analysts** need trustworthy tables to answer business questions.
* **Data Scientists** need clean, well-organised data before they can build any model.
* **Business teams** need dashboards that are correct and up to date.
* **Applications** sometimes need data fed back into them, such as for recommendations or fraud checks.

</details>

<details>
<summary><strong>Part 2: Why do you want to do this?</strong></summary>

This is a dropdown with text!
</details>