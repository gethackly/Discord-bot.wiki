# 1️⃣ Define the Features
We’ll first agree on what the bot will do (features, purpose, etc.).

### Overview
The Project Task Bot will assist in managing and tracking projects within the Discord server. It aims to simplify collaboration and automate routine administrative tasks.

### Features

#### Project Management
- Automatically create a dedicated channel for each new project.
- List all contributors involved in a specific project.
- Notify contributors when a member joins or leaves a project.

#### GitHub Integration
- Fetch and display the latest commits for a specified project using the GitHub API.
- Notify contributors of new commits or updates in real-time.

---

# 2️⃣ Pseudocode the Features

### Pseudocode for Contributors to Complete

#### **🅰️ Project Management Part**

**a) Create a dedicated channel for each project**
- What should happen when a user requests to create a project?
  - How do we check if the user has the necessary permissions?
  - How do we check if the channel already exists?
  - What should we include when creating the channel (e.g., nothing, description, objectives)?
  - What confirmation or message should we send to the user?

**b) List all contributors for a project**
- How do we retrieve the list of contributors for a project?
  - Where is this information stored (database, etc.)?
  - How should we display the list clearly?

**c) Notify contributors when a member joins or leaves a project**
- How do we notify contributors when someone joins the project?
  - What should we check before adding a member?
  - How do we notify all project members?
  
- How should we handle the case when a member leaves the project?
  - What should we check before removing a member?
  - How do we send a notification of the departure?

**d) Discord profile login**
  - The discord user needs to login to the github profile to track the users commit in the organization
  - This would be required for people who want to commit changes to the organization
  - set up OAuth authentication with GitHub
  - how it might work :- when the user joins the server , he/she will be promoted by a mention to login to github in order to get started with the commits (THIS WILL BE REQUIRED )


#### **🅱️ GitHub Integration Part**

**a) Fetch and display the latest commits for a project**
- How do we fetch commits from a GitHub repository?
  - Which API or method should we use?
`  Ans - we can use the "REST API endpoints for repository statistics" for accessing the data // https://docs.github.com/en/rest/metrics/statistics?apiVersion=2022-11-28`
  - How should we display the commit information (e.g., commit message, author, date)?
`  Ans - for starters we can show this information directly in a static format be printing the information in a string output `

**b) Notify contributors about new commits in real-time**
- How do we send a real-time notification when a new commit is pushed?
  - Should we use a GitHub webhook for this?
  - What should the notification message include to inform contributors?


---

# 3️⃣ Break into Tasks
From the pseudocode, we’ll create small coding tasks so anyone can pick one and start contributing.

---

# 4️⃣ Code the Bot
Once each code piece is done, we will have to bring everything together.

---

# 5️⃣ Test and Improve
Once it’s ready, we’ll test, fix bugs, and keep adding cool features!
