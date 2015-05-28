**platformwebservices extention isntallation process:**

1. Modify `%hybris-5_5_1\hybris\config\localextensions.xml` — add extention:

    ``` xml
    <extensions>
        ...
        <extension name="platformwebservices" />
    </extensions>
    ```
1. Run `ant clean all updateSystem`
1. Check that `platformwebservices` appear in extension list. In [http://localhost:9001/ws410/](http://localhost:9001/ws410/) you can see short manual for webservice Using [hybris 5 Developer Training Trails 5.4 - Part I - Core](https://wiki.hybris.com/display/R5T/hybris+5+Developer+Training+Trails+-+Part+I+-+Core).