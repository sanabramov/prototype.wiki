**For existing hybris installation**


Stop hybris server!  
git pull prototype from github  
1. Copy prototype/utils/config/localextensions.xml to hybris/config/  
2. Import sql dump (dump is in prototype/utils/mysql/Dump20151202-mysql56.zip archive; or \\EPUAKYIW2288\hybris\data\)  
3. Download sampledata extension from \\EPUAKYIW2288\hybris\data\. Copy sampledata folder to hybris/bin/ext-data/  
4. Import sql dump (dump is in prototype/utils/mysql/Dump20151202-mysql56.zip archive; or \\EPUAKYIW2288\hybris\data\)  
5. Delete hybris\data\media folder, then extract data.zip (\\EPUAKYIW2288\hybris\data\) content to hybris directory  
Start hybris  
Add all projects specified in \\EPUAKYIW2288\hybris\data\projects_to_add_to_workspace.txt to eclipse workspace  

---------

**For new hybris install**


Stop hybris server if running!  
1. Extract hybris dir from hybris distribution archive  
2. ant all  
3. Clone/copy prototype extension to bin/custom  
4. Configure mysql db in config/local.properties, add mysql connector  
5. Copy prototype/utils/config/localextensions.xml to hybris/config/  
6. Download sampledata extension from \\EPUAKYIW2288\hybris\data\. Copy sampledata folder to hybris/bin/ext-data/  
7. Import sql dump (dump is in prototype/utils/mysql/Dump20151202-mysql56.zip archive; or \\EPUAKYIW2288\hybris\data\)  
8. Extract data.zip (\\EPUAKYIW2288\hybris\data\) content to hybris directory  
9. ant clean all  
Start hybris  
Check that all projects specified in \\EPUAKYIW2288\hybris\data\projects_to_add_to_workspace.txt present in eclipse workspace  