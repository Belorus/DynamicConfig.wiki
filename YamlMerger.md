There are two tools coming.

 **YamlMerger**
 It merges two config files into one. For example one is for **production** second is for **QA**.
 
 common.yml:
 
    http:
        timeout:          10
        
prod.part.yml:

    http:
        base_url:         http://production.site.com

qa.part.yml:

    http:
        base_url:         http://qa.site.com
        timeout:          30          #QAs use fiddler/charles so they need more time
 

You can use it like this:

    YamlMerger.exe -i D:\DirectoryWithConfigs -o D:\OutputDirectory

After you will see prod.yml:

    http:
        timeout:          10
        base_url:         http://production.site.com
       
and qa.yml
        
    http:
        timeout:          30
        base_url:         http://qa.site.com
 