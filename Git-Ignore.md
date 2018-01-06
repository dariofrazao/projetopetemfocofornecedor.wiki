Este é o arquivo base gitignore para o Android. Esses arquivos são aqueles a serem ignorados quando você configurar seu ambiente android antes de submeter algum pull request.

```gitignore
 # built application files
 *.apk
 *.ap_
 
 # files for the dex VM
 *.dex
 
 # java class files
 *.class
 
 # generated files
 bin/
 gen/
 
 # Eclipse project files
	
 .metadata
 .classpath
 .project
 .externalToolBuilders/
 .settings/
 lint.xml
 project.properties
 
 .gradle
 .idea/
 /build
 **/build
 **/production
 
 # Local Configuration file (sdk path, etc.)
 local.properties
 
 # Android Studio
 import-summary.txt
 *.iml
 *.iws
 *.ipr
 *.swp
 
 # others
 *.o
 *.so
 *.log
 .DS_Store
 Thumbs.db
```

