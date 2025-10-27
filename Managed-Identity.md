 

### Create Managed Identity

<p>Welcome to the container-azure-deployment-api-mi wiki!</p>
<p>Create manage identity</p>
<p>🌐 1. Create or use an existing User Assigned Managed Identity</p>
<p>Go to Azure Portal → Search “Managed Identities” → select or create one:</p>
<p>Click “+ Create”</p>
<p>Select Subscription and Resource group</p>
<p>Give it a Name, click Review + Create → Create</p>
<p>✅ This identity will be used by GitHub Actions via OIDC.</p>


<img width="700" src="https://github.com/user-attachments/assets/78512701-6400-4bf9-9b1b-dda27aef19f3" />

### Add Federated Credential for GitHub
<ol start="2">
<li>Add a Federated Credential for GitHub</li>
</ol>
<p>Open the Managed Identity you just created.</p>
<p>In the left menu, go to “Federated credentials” → “+ Add credential”</p>
<p>In the wizard:</p>
<p>Federated credential scenario: choose GitHub Actions</p>
<p>Organization: enter your GitHub org or username</p>
<p>Repository: enter org/repo</p>
<p>Entity type: choose Branch</p>
<p>Branch name: enter main</p>
<p>Name: give it something like github-main-oidc</p>
<p>Click Add</p>
<p>✅ Now your GitHub Actions workflows from the main branch can authenticate to Azure without secrets.</p>

<img width="700" src="https://github.com/user-attachments/assets/5571a821-8984-4398-abd2-5288de3d2d6d" />


### Assign Roles to the Managed Identity
 
<ol start="3">
<li>Assign Roles to the Managed Identity
➕ ACR Push Role</li>
</ol>
<p>Go to your Container Registry in Azure Portal.</p>
<p>On the left, go to Access control (IAM) → Add role assignment</p>
<p>Choose Role = AcrPush → Next</p>
<p>Assign access to User assigned managed identity</p>
<p>Select your identity → Review + Assign</p>


### Create Container App

<img width="700" src="https://github.com/user-attachments/assets/7310d8a5-ba55-4c99-af45-f7e12269ee0d" />
  
<img width="700" src="https://github.com/user-attachments/assets/73208e46-7ce7-45e6-b50b-de3019af497d" /> 
<img width="700" src="https://github.com/user-attachments/assets/2748a4fd-b026-4576-958a-147045bad2f3" />
<img width="700" src="https://github.com/user-attachments/assets/08dcf103-d9d6-4e6a-8248-2745cd6eabb5" />


### Set Container App Contributor Role
 
<p>➕ Container App Contributor Role</p>
<p>Go to your Container App.</p>
<p>Again, Access control (IAM) → Add role assignment</p>
<p>Role = Contributor</p>
<p>Assign access to your managed identity → Review + Assign</p>
<p>✅ Now this identity can push images to ACR and update Container Apps.</p>



<img width="700" src="https://github.com/user-attachments/assets/4b2f0830-c0b6-4897-b8f4-440cd4245090" />
<img width="700" src="https://github.com/user-attachments/assets/b5a82b9c-df52-472b-b8ab-532758480fab" />
<img width="700" src="https://github.com/user-attachments/assets/8f13cf00-bd79-408c-ac4a-9c4be2e3ed80" />
<img width="700" src="https://github.com/user-attachments/assets/18f24da0-875c-4001-b125-d5bcbaa1b36c" />
<img width="700" src="https://github.com/user-attachments/assets/def3724e-23b9-4f4f-8dc5-e50f617cd77e" /> 

 
### Set Up GitHub for Workflow
 
<ol start="4">
<li>Get the Identity &amp; Subscription Info</li>
</ol>
<p>From the Managed Identity Overview page, copy:</p>
<p>Client ID → For AZURE_CLIENT_ID</p>
<p>Tenant ID → For AZURE_TENANT_ID</p>
<p>From the Subscription page (Search “Subscriptions” in portal):</p>
<p>Subscription ID → For AZURE_SUBSCRIPTION_ID</p>
<p>Add these three values as GitHub Actions Secrets:</p>
<p>AZURE_CLIENT_ID
AZURE_TENANT_ID
AZURE_SUBSCRIPTION_ID</p>
<p>👉 Go to GitHub → Repo Settings → Secrets and variables → Actions → New repository secret</p>
 
</div>
 
 