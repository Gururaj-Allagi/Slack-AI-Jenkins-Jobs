# Slack-AI-Jenkins-Jobs
**Summary**: Implement AI-Driven Slack ChatOps Workflow for Jenkins Job Triggering across Multi-Cloud Environments

**Solution**: From the Slack Channel, we can trigger Jenkins Job without connecting to any VPN, 
                 No need to remember or store the Jenkins Job path

# Description
**Objective**: Integrate an AI-powered ChatOps workflow into office Slack. This tool will serve two purposes:

**General AI Assistant**: Act as a generic chatbot (like ChatGPT/Copilot) for general questions.

**Jenkins Job Orchestrator:** Parse natural language requests to trigger specific Jenkins jobs in specific cloud environments, using an S3 bucket as an asynchronous request queue.

Note: Planning to extend with more features

**High-Level Architecture:** The system utilizes a 3-Bot architecture separated by an S3 buffer to handle asynchronous processing and multi-cloud deployment constraints.

**Bot 1 (Integrator):** Handles Slack interaction, AI processing, user confirmation, and pushing requests to S3.

**S3 Bucket:** Acts as the central request queue (buffer), and repo for tokens and list of all jobs from each clouds

**Bot 2 (Executor):** Polls S3, triggers the actual Jenkins job, and periodically stores all clouds jenkins jobs 

**Bot 3 (Watcher):** Monitors running jobs and reports final status/Allure results replay back to Slack.

Infrastructure Constraints & Deployment Strategy (CRITICAL)

**Cloud Environments:** We operate across any numbers of distinct cloud environments.

**Bot 1 Deployment:** Must run in ONLY ONE primary cloud environment (centralized intake).

**Bots 2 & 3 Deployment:** Must be deployed and run independently in ALL any numbers of cloud environments to manage jobs local to those environments.

**S3 Access:** The S3 bucket must be accessible (Read/Write/Delete) by the primary cloud (Bot 1) and all 16 peripheral clouds (Bots 2 & 3).

<img width="1265" height="788" alt="image" src="https://github.com/user-attachments/assets/f357f587-ef9a-48c8-bb35-a5b5627e46cf" />

# Acceptance Criteria (DoD)
Generic Chat: Sending a non-Jenkins related question to the bot results in a standard AI-generated response in Slack.

Job flow - Cancellation: User asks to trigger a job -> Bot proposes JSON -> User clicks "Cancel" -> Bot acknowledges cancellation and takes no further action.

Job flow - Confirmation: User clicks "Confirm" -> A JSON file appears in the designated S3 bucket.

Execution Latency: Within ~1 minute of confirmation, Bot 2 in the correct cloud environment picks up the file, triggers the job, posts the link to Slack, and deletes the S3 file.

Reporting Latency: Within ~1 minute of the target job finishing, Bot 3 posts the final Pass/Fail status and Allure report link to Slack.

Multi-Cloud Verification: The entire flow is tested and verified to work correctly when triggering a job intended for Cloud environment #1 AND Cloud environment #16.


