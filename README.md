# Student Companion Chatbot

## About the Project
Student Companion is a conversational chatbot prototype designed to assist students by providing academic information and responding to general student-related queries.

The chatbot was developed using Botpress, a platform for building conversational AI applications.

## Key Features
- Conversational interaction with students.
- Designed to provide basic academic information.
- Supports general student-related queries.

## Technology Used
- Botpress
- Conversational AI

Document Handling

- Supports uploading PDF documents for review.
- Can analyze document content and provide feedback on sections such as problem statements, objectives and system architecture.
- Can generate document-specific observations and identify areas that may need improvement.

Current Limitations

- The accuracy and completeness of document analysis may vary depending on PDF content and formatting.
- Further testing with different document types and file sizes is required.

Project Status

Prototype – Functional testing completed with 12 manual test scenarios. Further improvements and validation are planned.
## Project Status
Prototype – Further development planned.

## Live Chatbot Demo

Try the Student Companion chatbot here:

[Open Student Companion Chatbot](https://cdn.botpress.cloud/webchat/v5.0/shareable.html?configUrl=https://files.bpcontent.cloud/2026/09/17/06/20260917060151-HH9OCZUO.json)


Software Testing

The Student Companion chatbot was manually tested using 12 test scenarios to evaluate its functionality and response behaviour.

Test ID| Test Scenario|                   Result
TC01| Open chatbot|                       PASS
TC02| Welcome message|                    PASS
TC03| Greeting|                           PASS
TC04| Student information|                PASS
TC05| OOP explanation with Python example|PASS
TC06| Python variables explanation|       PASS
TC07| Unrelated query handling|           PASS
TC08| Invalid input handling|             PASS
TC09| Empty input handling|               PASS
TC10| PDF upload and document review|     PASS
TC11| Repeated questions|                 PASS
TC12| Multiple messages|                  PASS

Testing Summary: 12 out of 12 manual test scenarios passed.

Note: These results reflect the observed behaviour during manual testing. Further testing is required to evaluate reliability across different users, documents and input conditions.
