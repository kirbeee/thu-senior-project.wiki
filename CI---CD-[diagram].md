# deploy docunasarous 

powershell : 
```
cmd /C 'set "GIT_USER=<GITHUB_USERNAME>" && npm run deploy'
```
bash : 
``` 
USE_SSH=true npm run deploy
```