# Отладка в Goland  
- Установите плагин [EnvFile](https://github.com/ashald/EnvFile), который добавит возможность включить файл в конфигурацию запуска.  
- Откройте настройки сборки `Edit configuratons` -> `Go build`, выберите `Run Kind` - `Package`. Добавьте путь к пакету, например `soldr/cmd/api`  
- Откройте вкладку EnvFile, активируйте её и добавьте файл с расширением `.env` в пути до файлов.  
- Запустите  


# Отладка в VSCode  
Используйте файл `.vscode/launch.json`
Запускайте одну из доступных конфигураций отладки: 
- launch vxapi  
- launch vxserver  
- launch vxagent  
- launch web ui  