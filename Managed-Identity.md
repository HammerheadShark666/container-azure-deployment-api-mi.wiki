<img width="757" height="526" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498962816-78512701-6400-4bf9-9b1b-dda27aef19f3.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTYyODE2LTc4NTEyNzAxLTY0MDAtNGJmOS05YjFiLWRkYTI3YWVmMTlmMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wYzNmOWNmN2Q5MjljYjY5YjljNTcwMWRhNTAxOTlmZjhhN2EwY2EyZTNiZDU5NWFiYzY4NWFlOWQwZWMzYmZmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SE3emGM4Ksqyxco_mqdiJVDF3tRuDet_qXSBD-934Mw" content-type-secured-asset="image/png"> 
<p>Welcome to the container-azure-deployment-api-mi wiki!</p>
<p>Create manage identity</p>
<p>🌐 1. Create or use an existing User Assigned Managed Identity</p>
<p>Go to Azure Portal → Search “Managed Identities” → select or create one:</p>
<p>Click “+ Create”</p>
<p>Select Subscription and Resource group</p>
<p>Give it a Name, click Review + Create → Create</p>
<p>✅ This identity will be used by GitHub Actions via OIDC.</p>
<img width="757" height="526" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498962816-78512701-6400-4bf9-9b1b-dda27aef19f3.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTYyODE2LTc4NTEyNzAxLTY0MDAtNGJmOS05YjFiLWRkYTI3YWVmMTlmMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wYzNmOWNmN2Q5MjljYjY5YjljNTcwMWRhNTAxOTlmZjhhN2EwY2EyZTNiZDU5NWFiYzY4NWFlOWQwZWMzYmZmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SE3emGM4Ksqyxco_mqdiJVDF3tRuDet_qXSBD-934Mw" content-type-secured-asset="image/png">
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
<img width="892" height="869" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498969548-5571a821-8984-4398-abd2-5288de3d2d6d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY5NTQ4LTU1NzFhODIxLTg5ODQtNDM5OC1hYmQyLTUyODhkZTNkMmQ2ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jMDE0MjcwOGRlMWE3Njk4ZDhkYzY3MGFkOGU4YTJiZThmZTJlNjVhZmNlMDlhMGFiMDgxOWI5MDYzYjJkMWUxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.NuIJ7v3XpvzV1rz7AX2BvGwoCYhHReJDQ1q-M6MHhxg" content-type-secured-asset="image/png">
<ol start="3">
<li>Assign Roles to the Managed Identity
➕ ACR Push Role</li>
</ol>
<p>Go to your Container Registry in Azure Portal.</p>
<p>On the left, go to Access control (IAM) → Add role assignment</p>
<p>Choose Role = AcrPush → Next</p>
<p>Assign access to User assigned managed identity</p>
<p>Select your identity → Review + Assign</p>
<img width="1896" height="870" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498970101-7310d8a5-ba55-4c99-af45-f7e12269ee0d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTcwMTAxLTczMTBkOGE1LWJhNTUtNGM5OS1hZjQ1LWY3ZTEyMjY5ZWUwZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iYWQzM2JiZWVmM2E3YjdhNWY0MTZjZDVmMTBiYmVjMDMxYmFhZTliYWU1ZTc5ODVlYzkwYzFjNWI2ODE1NmI0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.3mAJ4rUm0gSozgqer1PPoLh9v-U-LH6ySzNzOwln-rY" content-type-secured-asset="image/png">
<div class="markdown-heading"><h1 class="heading-element">create container app</h1><a id="user-content-create-container-app" class="anchor" aria-label="Permalink: create container app" href="#create-container-app"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<img width="800" height="866" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498963918-73208e46-7ce7-45e6-b50b-de3019af497d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTYzOTE4LTczMjA4ZTQ2LTdjZTctNDVlNi1iNTBiLWRlMzAxOWFmNDk3ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wM2E5YjJjNmRkMDk1ZWNhYjBjNDFjMjI2MTQ2ZGI5YTc3MzFlZTY3YjE4YmU5YTBiYzEzYmJiYTY3ODY0MDY4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.D1D_sBXTD1QquZxpXqw63PfdEV1JF6gOUw5Y91fQBmE" content-type-secured-asset="image/png">
<img width="821" height="818" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498964111-2748a4fd-b026-4576-958a-147045bad2f3.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY0MTExLTI3NDhhNGZkLWIwMjYtNDU3Ni05NThhLTE0NzA0NWJhZDJmMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00ODI0NGMwZDEyZGM2OWUyYmU0MzRiYzllOTRjZGVhYmY3MWNjNDQ3MzhhNjEwYTM5YjEzNWNmZDM5OWQ4M2Q5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.7415McyGWysgF93UvXWsNP6a__Yp_WxE5288DYSxDsE" content-type-secured-asset="image/png">
<img width="784" height="648" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498964222-08dcf103-d9d6-4e6a-8248-2745cd6eabb5.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY0MjIyLTA4ZGNmMTAzLWQ5ZDYtNGU2YS04MjQ4LTI3NDVjZDZlYWJiNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00MGVhYTYzOGQ5YTg0ZWQ5NDEyZDM0MzY0NjQ3MTMzNWU4MGI2ZTI5OGVkZjI2NmI2MTMxZjVlNWY1ZTNiNjBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9d6ZNqSxAoxY62DKBNxWh4fUuqXF5ciKWk6d81dQu-M" content-type-secured-asset="image/png">
<p>➕ Container App Contributor Role</p>
<p>Go to your Container App.</p>
<p>Again, Access control (IAM) → Add role assignment</p>
<p>Role = Contributor</p>
<p>Assign access to your managed identity → Review + Assign</p>
<p>✅ Now this identity can push images to ACR and update Container Apps.</p>
<img width="1302" height="507" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498964694-4b2f0830-c0b6-4897-b8f4-440cd4245090.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY0Njk0LTRiMmYwODMwLWMwYjYtNDg5Ny1iOGY0LTQ0MGNkNDI0NTA5MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00OWQxNGViNjU4ZTkyOGE5OWM1ZmE1OWU0YTM0OTg2MzUxMmRlODdkYjI1OWUwNjkyYjRmODM5YzlhY2YwNDI2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.yysAvdRfs19mEDh51t4J8Wf1M1cTwc55AqLtpsjFuTE" content-type-secured-asset="image/png">
<img width="1908" height="620" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498965029-b5a82b9c-df52-472b-b8ab-532758480fab.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY1MDI5LWI1YTgyYjljLWRmNTItNDcyYi1iOGFiLTUzMjc1ODQ4MGZhYi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xN2U1YjM1ZGE3MzUwZWRhZmJkMjhjZTg1MzFlOWJhODFiNDdlMjBjYTE2ZTU4NmRlM2FlZjRiZmYzNTUzZWE1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.aGq2qy7q_dEKek9qpPmUqT0yTBBX9Pc-7Jk_YTckjl0" content-type-secured-asset="image/png">
<img width="1040" height="392" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498965251-8f13cf00-bd79-408c-ac4a-9c4be2e3ed80.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY1MjUxLThmMTNjZjAwLWJkNzktNDA4Yy1hYzRhLTljNGJlMmUzZWQ4MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNjA4OGQxMjA4ZGRjNjIzNzBmMzNhZWJjMjcwNTlhODE5ZDA3OGM5MjNmNTUwMWRiY2UyZjNiNjQyMmE4ZjBkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.nadd60cBdgpGXj1Rczawu-H_sHvd7R92o3vHhCpaRhY" content-type-secured-asset="image/png">
<img width="1434" height="565" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498970664-18f24da0-875c-4001-b125-d5bcbaa1b36c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTcwNjY0LTE4ZjI0ZGEwLTg3NWMtNDAwMS1iMTI1LWQ1YmNiYWExYjM2Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lNDY1ZTkxYjMzZjk5NDNiYWZjMjBmYjkwNTM4YjM3ZjNmYTk0MTQ0ZGU2NDRlYTlmZGFlZjRmY2Q0ZTQxOGE2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.xoRcYhe_ZMSSQwpAtuRVJe36eWoX2nf2EYXYMaOKHfs" content-type-secured-asset="image/png">
<img width="969" height="855" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498971358-def3724e-23b9-4f4f-8dc5-e50f617cd77e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTcxMzU4LWRlZjM3MjRlLTIzYjktNGY0Zi04ZGM1LWU1MGY2MTdjZDc3ZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMDE5YmZmNTZkMjI4MmVkN2UwNWIyM2UwNDU2ODBhZWNjY2QwNWE2N2NmMTU0YzAyMzg2YjkzYTI3NmNmY2M2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.uwJRMt25HLAV_vLS7zBQ6PyK3YTrfJ93LcKjXc978a4" content-type-secured-asset="image/png">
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
 

<!--EndFragment-->
</body>
</html><p>Welcome to the container-azure-deployment-api-mi wiki!</p>
<p>Create manage identity</p>
<p>🌐 1. Create or use an existing User Assigned Managed Identity</p>
<p>Go to Azure Portal → Search “Managed Identities” → select or create one:</p>
<p>Click “+ Create”</p>
<p>Select Subscription and Resource group</p>
<p>Give it a Name, click Review + Create → Create</p>
<p>✅ This identity will be used by GitHub Actions via OIDC.</p>
<img width="757" height="526" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498962816-78512701-6400-4bf9-9b1b-dda27aef19f3.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTYyODE2LTc4NTEyNzAxLTY0MDAtNGJmOS05YjFiLWRkYTI3YWVmMTlmMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wYzNmOWNmN2Q5MjljYjY5YjljNTcwMWRhNTAxOTlmZjhhN2EwY2EyZTNiZDU5NWFiYzY4NWFlOWQwZWMzYmZmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.SE3emGM4Ksqyxco_mqdiJVDF3tRuDet_qXSBD-934Mw" content-type-secured-asset="image/png">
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
<img width="892" height="869" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498969548-5571a821-8984-4398-abd2-5288de3d2d6d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY5NTQ4LTU1NzFhODIxLTg5ODQtNDM5OC1hYmQyLTUyODhkZTNkMmQ2ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jMDE0MjcwOGRlMWE3Njk4ZDhkYzY3MGFkOGU4YTJiZThmZTJlNjVhZmNlMDlhMGFiMDgxOWI5MDYzYjJkMWUxJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.NuIJ7v3XpvzV1rz7AX2BvGwoCYhHReJDQ1q-M6MHhxg" content-type-secured-asset="image/png">
<ol start="3">
<li>Assign Roles to the Managed Identity
➕ ACR Push Role</li>
</ol>
<p>Go to your Container Registry in Azure Portal.</p>
<p>On the left, go to Access control (IAM) → Add role assignment</p>
<p>Choose Role = AcrPush → Next</p>
<p>Assign access to User assigned managed identity</p>
<p>Select your identity → Review + Assign</p>
<img width="1896" height="870" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498970101-7310d8a5-ba55-4c99-af45-f7e12269ee0d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTcwMTAxLTczMTBkOGE1LWJhNTUtNGM5OS1hZjQ1LWY3ZTEyMjY5ZWUwZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1iYWQzM2JiZWVmM2E3YjdhNWY0MTZjZDVmMTBiYmVjMDMxYmFhZTliYWU1ZTc5ODVlYzkwYzFjNWI2ODE1NmI0JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.3mAJ4rUm0gSozgqer1PPoLh9v-U-LH6ySzNzOwln-rY" content-type-secured-asset="image/png">
<div class="markdown-heading"><h1 class="heading-element">create container app</h1><a id="user-content-create-container-app" class="anchor" aria-label="Permalink: create container app" href="[#create-container-app](https://github.com/HammerheadShark666/container-azure-deployment-api-mi/wiki#create-container-app)"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a></div>
<img width="800" height="866" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498963918-73208e46-7ce7-45e6-b50b-de3019af497d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTYzOTE4LTczMjA4ZTQ2LTdjZTctNDVlNi1iNTBiLWRlMzAxOWFmNDk3ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0wM2E5YjJjNmRkMDk1ZWNhYjBjNDFjMjI2MTQ2ZGI5YTc3MzFlZTY3YjE4YmU5YTBiYzEzYmJiYTY3ODY0MDY4JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.D1D_sBXTD1QquZxpXqw63PfdEV1JF6gOUw5Y91fQBmE" content-type-secured-asset="image/png">
<img width="821" height="818" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498964111-2748a4fd-b026-4576-958a-147045bad2f3.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY0MTExLTI3NDhhNGZkLWIwMjYtNDU3Ni05NThhLTE0NzA0NWJhZDJmMy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00ODI0NGMwZDEyZGM2OWUyYmU0MzRiYzllOTRjZGVhYmY3MWNjNDQ3MzhhNjEwYTM5YjEzNWNmZDM5OWQ4M2Q5JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.7415McyGWysgF93UvXWsNP6a__Yp_WxE5288DYSxDsE" content-type-secured-asset="image/png">
<img width="784" height="648" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498964222-08dcf103-d9d6-4e6a-8248-2745cd6eabb5.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY0MjIyLTA4ZGNmMTAzLWQ5ZDYtNGU2YS04MjQ4LTI3NDVjZDZlYWJiNS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00MGVhYTYzOGQ5YTg0ZWQ5NDEyZDM0MzY0NjQ3MTMzNWU4MGI2ZTI5OGVkZjI2NmI2MTMxZjVlNWY1ZTNiNjBiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.9d6ZNqSxAoxY62DKBNxWh4fUuqXF5ciKWk6d81dQu-M" content-type-secured-asset="image/png">
<p>➕ Container App Contributor Role</p>
<p>Go to your Container App.</p>
<p>Again, Access control (IAM) → Add role assignment</p>
<p>Role = Contributor</p>
<p>Assign access to your managed identity → Review + Assign</p>
<p>✅ Now this identity can push images to ACR and update Container Apps.</p>
<img width="1302" height="507" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498964694-4b2f0830-c0b6-4897-b8f4-440cd4245090.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY0Njk0LTRiMmYwODMwLWMwYjYtNDg5Ny1iOGY0LTQ0MGNkNDI0NTA5MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00OWQxNGViNjU4ZTkyOGE5OWM1ZmE1OWU0YTM0OTg2MzUxMmRlODdkYjI1OWUwNjkyYjRmODM5YzlhY2YwNDI2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.yysAvdRfs19mEDh51t4J8Wf1M1cTwc55AqLtpsjFuTE" content-type-secured-asset="image/png">
<img width="1908" height="620" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498965029-b5a82b9c-df52-472b-b8ab-532758480fab.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY1MDI5LWI1YTgyYjljLWRmNTItNDcyYi1iOGFiLTUzMjc1ODQ4MGZhYi5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT0xN2U1YjM1ZGE3MzUwZWRhZmJkMjhjZTg1MzFlOWJhODFiNDdlMjBjYTE2ZTU4NmRlM2FlZjRiZmYzNTUzZWE1JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.aGq2qy7q_dEKek9qpPmUqT0yTBBX9Pc-7Jk_YTckjl0" content-type-secured-asset="image/png">
<img width="1040" height="392" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498965251-8f13cf00-bd79-408c-ac4a-9c4be2e3ed80.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTY1MjUxLThmMTNjZjAwLWJkNzktNDA4Yy1hYzRhLTljNGJlMmUzZWQ4MC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jNjA4OGQxMjA4ZGRjNjIzNzBmMzNhZWJjMjcwNTlhODE5ZDA3OGM5MjNmNTUwMWRiY2UyZjNiNjQyMmE4ZjBkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.nadd60cBdgpGXj1Rczawu-H_sHvd7R92o3vHhCpaRhY" content-type-secured-asset="image/png">
<img width="1434" height="565" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498970664-18f24da0-875c-4001-b125-d5bcbaa1b36c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTcwNjY0LTE4ZjI0ZGEwLTg3NWMtNDAwMS1iMTI1LWQ1YmNiYWExYjM2Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1lNDY1ZTkxYjMzZjk5NDNiYWZjMjBmYjkwNTM4YjM3ZjNmYTk0MTQ0ZGU2NDRlYTlmZGFlZjRmY2Q0ZTQxOGE2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.xoRcYhe_ZMSSQwpAtuRVJe36eWoX2nf2EYXYMaOKHfs" content-type-secured-asset="image/png">
<img width="969" height="855" alt="image" src="https://private-user-images.githubusercontent.com/103519731/498971358-def3724e-23b9-4f4f-8dc5-e50f617cd77e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3NjE1Nzg2MTMsIm5iZiI6MTc2MTU3ODMxMywicGF0aCI6Ii8xMDM1MTk3MzEvNDk4OTcxMzU4LWRlZjM3MjRlLTIzYjktNGY0Zi04ZGM1LWU1MGY2MTdjZDc3ZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjUxMDI3JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI1MTAyN1QxNTE4MzNaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1mMDE5YmZmNTZkMjI4MmVkN2UwNWIyM2UwNDU2ODBhZWNjY2QwNWE2N2NmMTU0YzAyMzg2YjkzYTI3NmNmY2M2JlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCJ9.uwJRMt25HLAV_vLS7zBQ6PyK3YTrfJ93LcKjXc978a4" content-type-secured-asset="image/png">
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