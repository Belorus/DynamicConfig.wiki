**ConfigConstantGenerator**

It generates C# class with constants for all keys.
For the following config:

    http:
        timeout:          10
        base_url:         http://production.site.com

With help of

    ConfigConstantGenerator.exe -i configPath.yml -o ConfigConstants.cs -c Constants -n Namespace 

You will get:

    namespace Namespace
    {
        public class ConfigConstants
        {
	        public const string Http_Timeout = "http:timeout";
	        public const string Http_BaseUrl = "http:base_url";
        }
    {