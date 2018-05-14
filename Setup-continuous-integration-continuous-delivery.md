https://weblogs.asp.net/dixin/setup-continuous-integration-continuous-delivery-for-asp-net-core-sql-database-with-github-appveyor-and-azure
    

<p>I have a web project “Chinese Etymology (<a href="http://hanziyuan.net">http://hanziyuan.net</a>)” for searching Chinese character’s etymologies and ancient Chinese characters. It is developed with Microsoft tech stack – ASP.NET Core + SQL database. It is open source on GitHub. Its database is deployed to Azure SQL Database, and the website is deployed to Azure App Service. I will use this project to demonstrate the end-to-end workflow and setup for continuous integration/continuous delivery with AppVeyor. After these steps, when you commit code and push to your repository</p> <ul> <li>your code will be built automatically.  </li><li>tests will run automatically, connecting a staging SQL database with secured connection string info.  </li><li>your release build will be deployed to a staging environment on Azure automatically.</li></ul> <h1>AppVeyor</h1> <p>AppVeyor is a CI solution for Windows. It is free for open source projects. I used it quite a while for traditional .NET + SQL Server projects. It is extremely friendly to Microsoft technologies.</p> <p>To use AppVeyor with code in GitHub, just go to <a href="https://appveyor.com">https://appveyor.com</a>, log in with GitHub account. it also supports BitBucket and VSTS (Visual Studio Team Services). Then follow the UI to connect your GitHub repository. Then you need to place a appveyor.yml configuration file at the root of your repository. You can follow the <a href="https://www.appveyor.com/docs/appveyor-yml/" target="_blank">appveyor.yml reference</a> and create the file manually, and validate it with <a href="https://ci.appveyor.com/tools/validate-yaml" target="_blank">a validator provided by AppVeyor</a>. Or, you can go to your AppVeyor project, click “Settings”, follow te nice UI to fill in the customization, and then export a appveyor.yml file. </p> <p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_2.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb.png" width="682" height="595"></a></p> <p>AppVeyor has a <a href="https://www.appveyor.com/docs/build-configuration/" target="_blank">Build Configuration</a> document, showing its entire pipeline.</p> <blockquote> <ol> <li>Run <code>init</code> scripts  </li><li><strong>Clone</strong> repository into clone folder  <ul> <li>Checkout build commit  </li><li><code>cd</code> to clone folder</li></ul> </li><li>Restore build cache  </li><li>Run <code>install</code> scripts  </li><li>Patch <code>AssemblyInfo</code> and <code>.csproj</code> files  </li><li>Modify <code>hosts</code> files  </li><li>Start services  </li><li><strong>Build</strong>  <ul> <li>Run <code>before_build</code> scripts  </li><li>Run msbuild  </li><li>Run <code>after_build</code> scripts</li></ul> </li><li><strong>Test</strong>  <ul> <li>Run <code>before_test</code> scripts  </li><li>Discover and run tests  </li><li>Run <code>after_test</code> scripts</li></ul> </li><li>Call <code>build_success</code> webhooks  </li><li><strong>Package</strong> artifacts  </li><li><strong>Deployment</strong>  <ul> <li>Run <code>before_deploy</code> scripts  </li><li>Run all configured deployments  </li><li>Run <code>after_deploy</code> scripts</li></ul> </li><li><strong>Finalize</strong> successful builds:  <ul> <li>Call <code>deployment_success</code> webhooks  </li><li>Run <code>on_success</code> scripts  </li><li>Save build cache</li></ul> </li><li><strong>Finalize</strong> failed builds:  <ul> <li>Call <code>build_failure</code> webhooks  </li><li>Optionally save build cache  </li><li>Call <code>deployment_failure</code> webhooks  </li><li>Run <code>on_failure</code> scripts</li></ul> </li><li><strong>Finalize</strong> both successful and failed builds:  <ul> <li>Call <code>on_finish</code> scripts</li></ul></li></ol></blockquote> <h1>Initialize environment</h1> <p>My project is built with ASP.NET Core 2.0, so I used the build worker image “Visual Studio 2017”, and turned on .NET Core patching:</p><pre class="code"><span style="color: #2b91af">dotnet_csproj:
  patch: </span><span style="color: #a31515">true
  </span><span style="color: #2b91af">file: </span><span style="color: #a31515">'**\*.csproj'
  </span><span style="color: #2b91af">version: </span><span style="color: #a31515">'{version}'
  </span><span style="color: #2b91af">package_version: </span><span style="color: #a31515">'{version}'
  </span><span style="color: #2b91af">assembly_version: </span><span style="color: #a31515">'{version}'
  </span><span style="color: #2b91af">file_version: </span><span style="color: #a31515">'{version}'
  </span><span style="color: #2b91af">informational_version: </span><span style="color: #a31515">'{version}'</span></pre>
<p>I also used WebPack for the website UI, so I need install Node.js and NPM:</p><pre class="code"><span style="color: #2b91af">install:
</span><span style="color: black">- </span><span style="color: #2b91af">ps: </span><span style="color: #a31515">&gt;-
    Install-Product node 8</span></pre>
<p>By default, AppVeyor runs msbuild to build the solution. So before build, dotnet restore is needed to install all the NuGet packages. npm install is also needed to install all the NPM packages.</p>

<pre class="code"><span style="color: #2b91af">before_build:
</span><span style="color: black">- </span><span style="color: #2b91af">cmd: </span><span style="color: #a31515">&gt;-
    dotnet restore


    cd ./src/Etymology.Web

    npm install

    cd ../..</span></pre>

<p>Now it is good to build.</p>
<h1>Run tests</h1>
<p>I am using MSTest framework. After build, the tests will be automatically discovered:</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_16.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_7.png" width="196" height="118"></a></p>
<h2>Connect to Azure SQL database with secure variables</h2>
<p>My tests needs to connect to Azure SQL database to run. In this case, we can hide the secretes in connection string with secure variables. The following is the settings file containing the connection string:</p><pre class="code"><span style="color: black">{
  </span><span style="color: #2e75b6">"ConnectionStrings"</span><span style="color: black">: {
    </span><span style="color: #2e75b6">"Etymology"</span><span style="color: black">: </span><span style="color: #a31515">"Server=tcp:{server}.database.windows.net,1433;Initial Catalog={database};Persist Security Info=False;User ID={user};Password={password};MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;"
  </span><span style="color: black">}
}</span></pre>
<p>This file is committed to repository and exposed to public. Now encrypt the real values in AppVeyor with <a href="https://ci.appveyor.com/tools/encrypt" target="_blank">its encryption tool</a> or UI:</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_18.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_8.png" width="584" height="269"></a></p>
<p>Now these encrypted secretes can go to appveyor.yml and expose to public, along with other <a href="https://www.appveyor.com/docs/environment-variables/" target="_blank">environment variables</a>:</p><pre class="code"><span style="color: #2b91af">environment:
  Server:
    secure: </span><span style="color: #a31515">TvXoVEeYYNoo2cXBZTeGuQ==
  </span><span style="color: #2b91af">Database:
    secure: </span><span style="color: #a31515">VoBmaLf7l0+NV1kGgG+wPg==
  </span><span style="color: #2b91af">User:
    secure: </span><span style="color: #a31515">UzHGGTiu63CYQPT9rPKhJA==
  </span><span style="color: #2b91af">Password:
    secure: </span><span style="color: #a31515">si1rZXqiINGCaeQU0Oh7hg==
  </span><span style="color: #2b91af">APPVEYOR_RDP_PASSWORD:
    secure: </span><span style="color: #a31515">aii6TuA5V1pzlqRiUOXyTQ==
  </span><span style="color: #2b91af">ASPNETCORE_ENVIRONMENT: </span><span style="color: #a31515">Staging</span></pre>
<p>In AppVeyor, these secure variables can be access just like othernormal environment variables. So before build, just replace the connection string with decrypted values:</p><pre class="code"><span style="color: #2b91af">install:
</span><span style="color: black">- </span><span style="color: #2b91af">ps: </span><span style="color: #a31515">&gt;-
    Install-Product node 8


    $file = "$($env:appveyor_build_folder)\src\Etymology.Web\Server\settings.$($env:ASPNETCORE_ENVIRONMENT).json"

    (Get-Content $file).Replace("{server}", $env:Server).Replace("{database}", $env:Database).Replace("{user}", $env:User).Replace("{password}", $env:Password) | Set-Content $file</span></pre>
<p>Now the settings file has the real connection string info.</p>
<h2>Connect to on-premise SQL Server database</h2>
<p>What if on-premise SQL Server is used? I have an .NET Framework project using .mdf and ldf files with SQL Server LocalDB. In AppVeyor, I just enable SQL Server, attach the .mdf and ldf files, and update the connection string:</p><pre class="code"><span style="color: #2b91af">services: </span><span style="color: #a31515">mssql2016
</span><span style="color: #2b91af">before_test:
</span><span style="color: black">- </span><span style="color: #2b91af">ps: </span><span style="color: #a31515">&gt;-
    $server = "(local)\SQL2016"

    $database = "AdventureWorks"


    # Replace the db connection with the local instance.

    $configPath = "$($env:appveyor_build_folder)\EntityFramework.Functions.Tests\bin\$($env:CONFIGURATION)\EntityFramework.Functions.Tests.dll.config"

    $config = (gc $configPath) -as [xml]

    $config.SelectSingleNode('//connectionStrings/add[@name="EntityFramework.Functions.Tests.Properties.Settings.AdventureWorksConnectionString"]').connectionString = "Server=$server; Database=$database; Trusted_connection=true"

    $config.Save($configPath)


    # Attach mdf to local instance.

    $databaseDirectory = "$($env:appveyor_build_folder)\Data"

    $mdfPath = join-path $databaseDirectory "AdventureWorks_Data.mdf"

    $ldfPath = join-path $databaseDirectory "AdventureWorks_Log.ldf"

    sqlcmd -S "$server" -Q "Use [master]; CREATE DATABASE [$database] ON (FILENAME = '$mdfPath'),(FILENAME = '$ldfPath') FOR ATTACH"

    sqlcmd -S "$server" -Q "Use [$database]; EXEC sys.sp_configure @configname = N'clr enabled', @configvalue = 1;"

    sqlcmd -S "$server" -Q "Use [$database]; RECONFIGURE;"</span></pre>
<h1>Deploy to Azure</h1>
<p>First got to Azure, create a App Service on Azure. If you do not have an Azure account/subscription, you can go to Dev Essentials and get a free one. Here I created a App Service of free pricing tier from <a href="https://portal.azure.com">https://portal.azure.com</a>. Since my code detects the environment, I also used the portal to add environment variable “ASPNETCORE_ENVIRONMENT”, and set it to “Staging”.</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_4.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_1.png" width="804" height="247"></a></p>
<p>Also create a user name/password for deployment:</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_6.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_2.png" width="595" height="435"></a></p>
<p>Now go to AppVeyor.By default, AppVeyor calls msbuild to build the solution, which is good for .NET Core projects. For my ASP.NET Core projects, I run the “dotnet publish” after running tests to export all binaries and resources (HTML, CSS, JavaScript, images, settings) to a Publish/{BuildConfiguration} directory.</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_10.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_4.png" width="581" height="111"></a></p>
<p>Since only the release build needs to be deployed, create an artifact “PublishRelease”, which can be viewed as an alias pointing to the Publish/Release directory.</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_14.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_6.png" width="657" height="122"></a></p>
<p>Then enable packaging for xcopy deployment:</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_12.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_5.png" width="364" height="98"></a></p>
<p>And specify the Azure deployment credential user name and password created just now, as well as the above artifact to deploy:</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_8.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_3.png" width="513" height="621"></a></p>
<p>The YAML will be like this:</p><pre class="code"><span style="color: #2b91af">build:
  publish_wap_xcopy: </span><span style="color: #a31515">true
  </span><span style="color: #2b91af">parallel: </span><span style="color: #a31515">true
  </span><span style="color: #2b91af">verbosity: </span><span style="color: #a31515">detailed
</span><span style="color: #2b91af">after_test:
</span><span style="color: black">- </span><span style="color: #2b91af">ps: </span><span style="color: #a31515">dotnet publish ./src/Etymology.Web/Etymology.Web.csproj -c $env:CONFIGURATION -o ../../Publish/$env:CONFIGURATION
</span><span style="color: #2b91af">artifacts:
</span><span style="color: black">- </span><span style="color: #2b91af">path: </span><span style="color: #a31515">./Publish/Release
  </span><span style="color: #2b91af">name: </span><span style="color: #a31515">PublishRelease
</span><span style="color: #2b91af">deploy:
</span><span style="color: black">- </span><span style="color: #2b91af">provider: </span><span style="color: #a31515">AzureAppServiceZipDeploy
  </span><span style="color: #2b91af">appservice_environment: </span><span style="color: #a31515">false
  </span><span style="color: #2b91af">website: </span><span style="color: #a31515">etymologystaging
  </span><span style="color: #2b91af">username: </span><span style="color: #a31515">dixinyan
  </span><span style="color: #2b91af">password:
    secure: </span><span style="color: #a31515">aii6TuA5V1pzlqRiUOXyTQ==
  </span><span style="color: #2b91af">artifact: </span><span style="color: #a31515">PublishRelease</span></pre>
<p>The Debug build will not be deployed:</p>
<blockquote>
<p>[00:11:22] Collecting artifacts...<br>[00:11:23] No artifacts found matching 'Publish\Release' path<br>[00:11:23] Deploying using AzureAppServiceZipDeploy provider<br>[00:11:23] No Zip artifacts were found. Only Zip artifacts can be published as Azure App Service Zip Push Deploy. Make sure you have specified correct artifacts filter.<br>[00:11:23] If you are using AppVeyor Web Application packaging, please ensure that you selected 'Package Web Applications for XCopy deployment' ('publish_wap_xcopy: true' in YAML).<br>[00:11:23] Build success</p></blockquote>
<p>And the Release build will be deployed:</p>
<blockquote>
<p>[00:10:36] Collecting artifacts...<br>[00:10:36] Found artifact 'Publish\Release' matching 'Publish\Release' path<br>[00:10:36] Uploading artifacts...<br>[00:10:36] <br>[00:10:40] [1/1] PublishRelease...Zipping to PublishRelease.zip<br>[00:10:40] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...1%<br>[00:10:40] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...10%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...20%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...30%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...40%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...50%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...60%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...70%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...80%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...90%<br>[00:10:41] [1/1] Publish\PublishRelease.zip (19,221,277 bytes)...100%<br>[00:10:41] Deploying using AzureAppServiceZipDeploy provider<br>[00:10:58] Deploying "PublishRelease.zip" to "*****staging" site...OK<br>[00:10:59] Build success</p></blockquote>
<h1>Remote desktop debugging</h1>
<p>AppVeyor also supports debugging with remote desktop. To enable this,&nbsp; add a secure variable “APPVEYOR_RDP_PASSWORD”, which will be your remote desktop password. Then add the following command:</p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_20.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; margin: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/Continuous-Integration-with-GitHub-AppVe_2A0D/image_thumb_9.png" width="567" height="102"></a></p>
<p>It will print the connection info at the very beginning of the build console:</p>
<blockquote>
<p>[00:00:00] Build started<br>[00:00:00] iex ((new-object net.webclient).DownloadString('<a href="https://raw.githubusercontent.com/appveyor/ci/master/scripts/enable-rdp.ps1'))">https://raw.githubusercontent.com/appveyor/ci/master/scripts/enable-rdp.ps1'))</a><br>[00:00:03] Remote Desktop connection details:<br>[00:00:03]&nbsp;&nbsp; Server: 67.225.139.254:33923<br>[00:00:03]&nbsp;&nbsp; Username: appveyor</p></blockquote>
<p>You may get an authentication error due to CredSSP encryption oracle remediation: </p>
<p><a href="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/dbe535fb50d4_1579/image_6.png"><img title="image" style="border-left-width: 0px; border-right-width: 0px; background-image: none; border-bottom-width: 0px; padding-top: 0px; padding-left: 0px; display: inline; padding-right: 0px; border-top-width: 0px" border="0" alt="image" src="https://aspblogs.blob.core.windows.net/media/dixin/Windows-Live-Writer/dbe535fb50d4_1579/image_thumb_2.png" width="469" height="193"></a></p>
<p>If so, please follow <a href="https://weblogs.asp.net/dixin/remote-desktop-connection-authentication-error-due-to-credssp-encryption-oracle-remediation" target="_blank">another post of mine</a>.</p>
<p>The full appveyor.yml can be viewed on GitHub: <a title="https://github.com/Dixin/Etymology/blob/master/appveyor.yml" href="https://github.com/Dixin/Etymology/blob/master/appveyor.yml">https://github.com/Dixin/Etymology/blob/master/appveyor.yml</a>.</p>