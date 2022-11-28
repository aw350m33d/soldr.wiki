# Debugging with Goland

- Install [EnvFile](https://github.com/ashald/EnvFile) plugin, which will add ability to include file in Run configuration.  
- Open `Edit configuratons` -> `Go build`, select `Run Kind` - `Package`. Add package path, for example `soldr/cmd/api`  
- Open EnvFile tab, enable it and add `.env` file to file paths.  
- Run  


# Debugging wtin VSCode

Use `.vscode/launch.json`

Launch on of the available debug tasks:  
- launch vxapi  
- launch vxserver  
- launch vxagent  
- launch web ui  