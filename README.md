# New Agent Object Testing

## Important Testing Information
- Test in canary (eastus2euap) and westus2
- Use an allowlisted subscription

## Instructions
1. Create an Azure AI Foundry resource and project
2. Create a vnext hosted agent v2 in that project
3. Invoke the agent using the new agent stable endpoint

### Date Plane - Invoke your agent endpoint
- To get access token from the command prompt run:
  - az login
  - az account get-access-token --resource 'https://ai.azure.com' --query accessToken -o tsv

## REST API Testing in VSCode
- Clone this repo and open in VS Code
- Install the [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
- Open the .http file in VSCode
- Replace the variables (@variable_name) with appropriate values
