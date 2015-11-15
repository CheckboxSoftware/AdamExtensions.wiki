Every ADAM extensions requires the installation steps below to be run. Additional steps are explained per extension, but you should always first run through this.

# How to deploy to Config studio (aka System)
* download sources and build them
* copy the built dll (CbxSw.AdamExtensions.ConfigStudio.dll) to the bin folder of Config studio
* open the studio's web.config and add the xml below in the /configuration/adam.web.studio section:
```xml
<studioExtensions>
  <providers>
	<add type="CbxSw.AdamExtensions.ConfigStudio.StudioStartup, CbxSw.AdamExtensions.ConfigStudio" />
  </providers>
</studioExtensions>
```
From this point on the extensions are active and will be up and running.
Some translations might be missing or you might want to further configure the extensions so they are better visible.
