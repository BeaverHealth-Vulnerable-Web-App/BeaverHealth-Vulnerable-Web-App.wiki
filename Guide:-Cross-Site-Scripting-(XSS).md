# Guide: Cross Site Scripting (XSS)

## Overview

This guide will help you understand and exploit both the Stored and Reflective Cross Site Scripting (XSS) vulnerabilities in the application.

## Vulnerability Toggles

By default, the application implements input sanitization on the Patient Feedback page for both comment storage and comment search. To make the application vulnerable to Stored and Reflective XSS, navigate to the **Vulnerability Toggles** page and enable the *Stored Cross Site Scripting* and the *Reflective Cross Site Scripting* toggles. Once enabled, input sanitization will be turned off and the Patient Feedback page can now be exploited via **injection**.

## Discovering/Exploiting Both Stored and Reflective XSS

When you are discovering both types of XSS within an application, the same method is applied but looking at the distinction in persistence of the outputs will be the telling difference. Along with that, when you are discovering if an application has an XSS vulnerability you are also exploiting it as well.

### Step 1: Identify User Inputs

- Navigate to the Patient Feedback page if not already there.
- Notice that there are two user input sections on the page being the *Add Comment* and *Search Comments* boxes.
- Interact with them and understand what they do. Make a comment and then search for the comment that you made.

### Step 2: Injecting Code

#### Step 2.1: Discovering/Exploiting Stored XSS

- Open up the development console within your browser by pressing `F12` and navigating to the **Console** tool and notice how no output is there.
- Keeping the console up, start making a comment within the *Add Comment* input section and select any patient from the dropdown, but when you are going to write the comment write this: `<script>console.log("Hello World!");</script>` and click the **SUBMIT FEEDBACK** button.
- After the page refreshes, notice three things that have happened:
    1. The comment you typed isn't appearing on the webpage.
        - This is because the text that we entered was valid Javascript code to the browser and since Javascript by itself isn't visible, it isn't shown but executed instead
    2. Within the **Console** tool, you can see the text that we typed in within the `console.log` function appears since the code we injected was executed.
    3. No matter how many times you refresh the page, the comment text will not show and the output to the **Console** will be the same.
- We now know that this is a Stored XSS Vulnerability due to the persistence of the code that we injected.

#### Step 2.2: Discovering/Exploiting Reflective XSS

- Open up the development console (if not opened already) within your browser by pressing `F12` and navigating to the **Console** tool and notice how no output is there.
- Keeping the console up, go to the *Search Comments* section and write this as the search name: `<script>console.log("Hello World!");</script>` and click the **SEARCH** button.
- After the page refreshes, notice three things that have happened:
    1. The comment you typed isn't appearing on the webpage after the *Showing results for:* text.
        - This is because the text that we entered was valid Javascript code to the browser and since Javascript by itself isn't visible, it isn't shown but executed instead
    2. Within the **Console** tool, you can see the text that we typed in within the `console.log` function appears since the code we injected was executed.
    3. However, if you click on the **SEE ALL POSTS** button, this code will disappear.
- We now know that this is a Reflective XSS Vulnerability due to the non-persistence of the code that we injected.

## Summary

By enabling the both of the Cross Site Scripting vulnerabilities, you were able to:

- Find how to notice both a Stored and Reflective XSS vulnerability on a web application
-
- Bypass access restrictions by force browsing to hidden pages
- Escalate privileges by modifying your user roles
- Gain access to sensitive information that was originally off-limits

This demonstrates why proper sanitization and validation of user input is crucial in applications that will store and .

## References

[XSS HackTricks](https://book.hacktricks.wiki/en/pentesting-web/xss-cross-site-scripting/index.html)
