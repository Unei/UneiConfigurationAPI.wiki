<div class="project-description" data-user-content="">
                <p>&nbsp;</p>
<p><img src="https://i.imgur.com/aNvYh4Z.png" alt="UneiConfiguration banner" width="800" height="250"></p>
<hr>
<p>&nbsp;</p>
<h2 id="title-1"><span style="font-size:36px;font-family:'arial black', sans-serif"><strong>Description</strong></span></h2>
<p>&nbsp;</p>
<p>UneiConfiguration is a plugin made by the UNEI developer team.</p>
<p>It allows other developers to easily read, create and manage configurations.</p>
<p>It supports a large variety of&nbsp;formats such as&nbsp;YAML, JSON, NBT, SQL, CSV, Java Properties (<em>.properties</em> and <em>.lang</em> files), or even "raw binary".</p>
<p>&nbsp;</p>
<p>It aims at&nbsp;making it easier for developers to use other formats than YAML, since some of them&nbsp;are often more appropriate and more efficient to store different types of data.</p>
<p>UneiConfiguration also makes it incredibly simple to retrieve information from files such as <em>.dat</em>&nbsp;informations in Minecraft worlds, and even modify them.</p>
<p>&nbsp;</p>
<h3 id="title-1-1"><span style="font-size:18px"><strong>Commands? Permissions?</strong></span></h3>
<p>&nbsp;</p>
<p>In fact,&nbsp;UneiConfiguration is an API, or <span style="text-decoration:underline">A</span>pplication <span style="text-decoration:underline">P</span>rogramming <span style="text-decoration:underline">I</span>nterface.</p>
<p>If you are not familiar with programming, this means that the plugin itself <em>"doesn't do anything"</em>.</p>
<p>More precisely, it doesn't add any command or behavior to the game, thus doesn't have&nbsp;any permission.</p>
<p>&nbsp;</p>
<p>Though,&nbsp;other developers are able to download this plugin and use it as an API in their own plugins.</p>
<p>If you install any plugin that uses UneiConfiguration, you will have to install this&nbsp;too on your server for the plugin&nbsp;to work properly.</p>
<p>&nbsp;</p>
<hr>
<p>&nbsp;</p>
<h2 id="title-2"><span style="font-size:36px"><strong>How to use the plugin</strong></span></h2>
<p>&nbsp;</p>
<p>UneiConfiguration is built in two different ways for each version:</p>
<p>&nbsp;</p>
<h3 id="title-2-1"><span style="font-size:18px"><strong>As a Bukkit plugin<strong>&nbsp;</strong><em>(UneiConfiguration-x.x.x.jar)</em></strong></span></h3>
<p>To use UneiConfiguration as a plugin, simply install it on your server and add it as dependency in your <em>plugin.yml</em> as well as in your IDE.</p>
<p>You will then be able to use the API as showed below.</p>
<p>We also suggest that you check if UneiConfiguration is installed and, if it isn't, fallback to Bukkit's default YAML configuration system.</p>
<p>If you do this, make sure to add UneiConfiguration in&nbsp;<em>soft-depend</em> rather than <em>depend</em> in your <em>plugin.yml</em> file.</p>
<p>Also note that this version is also the one to use&nbsp;if you are on BungeeCord, Forge...</p>
<p>&nbsp;</p>
<h3 id="title-2-2"><span style="font-size:18px"><strong>Standalone <em>(UneiConfiguration-with-dependencies-x.x.x.jar)</em></strong></span></h3>
<p>If you use UneiConfiguration in an application outside of Minecraft, we&nbsp;use custom-coded classes to parse and serialize data in each of the format supported.</p>
<p>This is also necessary for really old versions of&nbsp;Bukkit, since the APIs we use ourselves are not always available.</p>
<p>That way, you don't have to bother loading any other class for&nbsp;UneiConfiguration to&nbsp;work, you just have to use the regular API like you would do on a regular, updated Bukkit&nbsp;server, and it will work exactly the same!&nbsp;</p>
<p>&nbsp;</p>
<h3 id="title-2-3"><strong><span style="font-size:18px">Using maven</span></strong></h3>
<p>&nbsp;</p>
<p><span style="font-size:14px">To use UneiConfiguration in your plugin we <strong>recomend</strong> to use maven to add it as a dependency to your project.</span></p>
<p><span style="font-size:14px">To do that, you will first have to add our maven repository, which is hosted on GitLab Pages, to your <em>pom.xml</em>. Simply place the following code inside the <em>&lt;repositories&gt;</em> tag (next to the spigot-repo, bungeecord-repo and any other if you have one already, or if you don't, create a <em>&lt;repositories&gt;</em> tag):</span></p>
<pre>&lt;repository&gt;
  &lt;id&gt;unei-repo&lt;/id&gt;
  &lt;url&gt;https://unei.gitlab.io/maven/&lt;/url&gt;
&lt;/repository&gt;</pre>
<p>You will now have access to our projects, but you will not have access to UneiConfiguration's API yet, so you will&nbsp;have to add the following code in the <em>&lt;dependencies&gt;</em> tag, often under the <em>&lt;repositories&gt;</em> tag. If you want to use a specific version, you should replace the version number "LATEST" with the one you want to use:</p>
<pre>&lt;dependency&gt;
  &lt;groupId&gt;me.unei&lt;/groupId&gt;
  &lt;artifactId&gt;uneiconfiguration-api&lt;/artifactId&gt;
  &lt;version&gt;LATEST&lt;/version&gt;
  &lt;!-- &lt;classifier&gt;jar-with-dependencies&lt;/classifier&gt; --&gt;
  &lt;scope&gt;provided&lt;/scope&gt;
  &lt;!-- &lt;optional&gt;true&lt;/optional&gt; --&gt;
&lt;/dependency&gt;</pre>
<p>You can change two things other than the version:</p>
<p><strong>•&nbsp;Do you want the version&nbsp;with or without all the dependencies packaged?</strong></p>
<p>If you know which version you are going to use, it is good practice to use this one in your dependencies.&nbsp;But if you don't know, you can simply use the normal version, without dependencies, by default, and you can always change if you have any problem later on.</p>
<p><strong>To use the version with dependencies, uncomment </strong>(by removing "&lt;!--" and "--&gt;")<strong> the <em>&lt;classifier&gt;</em> tag in the code given above.</strong></p>
<p>&nbsp;</p>
<p><strong>• Do you have a backup plan for configurations?</strong></p>
<p>If you do, for example if you use Bukkit's configuration system in case UneiConfiguration is not available, then you should set the UneiConfiguration as optional. To do that, you will first have to move UneiConfiguration to <em>soft-depend&nbsp;</em>rather than <em>depend</em> in your <em>plugin.yml</em>.</p>
<p>Then,&nbsp;<strong>if your project can work without UneiConfiguration</strong> (even if some features will be disabled)<strong>, uncomment </strong>(by removing "&lt;!--" and "--&gt;")<strong> the <em>&lt;</em></strong><strong><em>optional&gt;</em> tag in the code given above.</strong></p>
<p>&nbsp;</p>
<h3 id="title-2-4"><strong><span style="font-size:18px">Using the JAR file in&nbsp;your IDE</span></strong></h3>
<p>&nbsp;</p>
<p>If you prefer not to use maven, you can simply add the JAR file to your IDE (Eclipse, IntelliJ, Atom...).</p>
<p>Since it is really different in each IDE, we will not make a detailed work through, but you can lookup a tutorial for yours specifically.</p>
<p>The JAR you will have to use in your IDE is the one you would have downloaded if you used it on a server, this means you can click the <em>Download</em> button on this page to get the latest version (without-dependencies).</p>
<p>If your IDE lets you&nbsp;add the javadocs too, you can download them on our GitLab Pages website: <a href="/linkout?remoteUrl=https%253a%252f%252funei.gitlab.io%252f" rel="nofollow">https://unei.gitlab.io/</a></p>
<p>Even if,&nbsp;usually, the JavaDoc should also be included in the main JAR file so that you don't <em>have</em> to add another one&nbsp;separately.</p>
<p>&nbsp;</p>
<h3 id="title-2-5"><strong><span style="font-size:18px">Supported versions</span></strong></h3>
<p>&nbsp;</p>
<p>If you use Bukkit for <strong>Minecraft 1.8 or&nbsp;later</strong>, you can safely use the regular version of the plugin, entitled <strong><em>UneiConfiguration-x.x.x.jar</em></strong>&nbsp;it will be faster to load and smaller as it does not contain duplicate code that would have to be loaded uselessly since these versions of Minecraft already provide them.</p>
<p>&nbsp;</p>
<p>If you use Bukkit for <strong>Minecraft 1.7 or before</strong>&nbsp;(or even if your project doesn't require&nbsp;Bukkit), you will have to use the version with all our dependencies packaged in the JAR, entitled <strong><em>UneiConfiguration-with-dependencies-x.x.x.jar</em></strong>, since some of them are not included in Bukkit by default in these version. It&nbsp;can sometimes be 5 times heavier than the regular version, so it will be longer to download and slightly slower to load on the server, unfortunately.</p>
<p>&nbsp;</p>
<p>Note that UneiConfiguration has been tested and will work on all versions from <strong>Bukkit 0.0.0 upto Bukkit 1.13.2</strong>, and works fine without any error. Yes, that's from&nbsp;<strong>the first build of Bukkit</strong>, ever, <strong>to the latest build</strong>, as of writing this at least.</p>
<p>We also have designed it not to break in future releases, but it could happen, so encounter&nbsp;any&nbsp;error, please wait a few days after a Bukkit update and check this page to see if there are any fixes, or report it in the "Issues" tab above.</p>
<p>&nbsp;</p>
<p>UneiConfiguration also works fine on <strong>Spigot</strong>, PaperSpigot and most of the derivates.</p>
<p>We are working on making it compatible on <strong>Forge</strong> and other modded servers, as well as <strong>BungeeCord</strong>.</p>
<p>Even though it is not yet optimized for these platforms, you can still use it without any major issue.</p>
<p>&nbsp;</p>
<hr>
<p>&nbsp;</p>
<h2 id="title-3"><span style="font-size:36px"><strong>Developer API</strong></span></h2>
<p>&nbsp;</p>
<p>Here are a few examples of how to use our API in your plugin for each of the supported formats (it will work the same in a regular Java application if you adapt the arguments&nbsp;to work with your setup).</p>
<p>&nbsp;</p>
<h3 id="title-3-1"><strong><span style="font-size:18px">YAML Configuration Example</span></strong></h3>
<pre>IYAMLConfiguration yamlConfig = Configurations.newYAMLConfig(plugin.getDataFolder(), "fileName");
IConfiguration yamlSubConfig = yamlConfig.getSubSection("sub_section_name");
yamlSubConfig.setString("key", "value");
yamlSubConfig.setInteger("more_sub_section.keyInt", 42);
yamlConfig.save();

yamlConfig.reload();
String value = yamlConfig.getString("sub_section_name.key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-2"><span style="font-size:18px"><strong>NBT Configuration Example</strong></span></h3>
<pre>INBTConfiguration nbtConfig = Configurations.newNBTConfig(plugin.getDataFolder(), "fileName");
IConfiguration nbtSubConfig = nbtConfig.getSubSection("sub_section_name");
nbtSubConfig.setString("key", "value");
nbtSubConfig.setInteger("more_sub_section.keyInt", 42);
nbtConfig.save();

nbtConfig.reload();
String value = nbtConfig.getString("sub_section_name.key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-3"><span style="font-size:18px"><strong>JSON Configuration Example</strong></span></h3>
<pre>IJSONConfiguration jsonConfig = Configurations.newJSONConfig(plugin.getDataFolder(), "fileName");
IConfiguration jsonSubConfig = jsonConfig.getSubSection("sub_section_name");
jsonSubConfig.setString("key", "value");
jsonSubConfig.setInteger("more_sub_section.keyInt", 42);
jsonConfig.save();

jsonConfig.reload();
String value = jsonConfig.getString("sub_section_name.key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-4"><span style="font-size:18px"><strong>SQLite Configuration Example</strong></span></h3>
<pre>ISQLiteConfiguration sqliteConfig = Configurations.newSQLiteConfig(plugin.getDataFolder(), "fileName");
IConfiguration sqliteSubConfig = sqliteConfig.getSubSection("sub_section_name");
sqliteSubConfig.setString("key", "value");
sqliteSubConfig.setInteger("more_sub_section.keyInt", 42);
sqliteConfig.save();

sqliteConfig.reload();
String value = sqliteConfig.getString("sub_section_name.key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-5"><span style="font-size:18px"><strong>Flat SQLite Configuration Example</strong></span></h3>
<pre>IFlatSQLiteConfiguration sqliteConfig = FlatConfigurations.newFlatSQLiteConfig(plugin.getDataFolder(), "fileName");
sqliteConfig.setString("key", "value");
sqliteConfig.setInteger("not_a_section.keyInt", 42);
sqliteConfig.save();

sqliteConfig.reload();
String value = sqliteConfig.getString("key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-6"><span style="font-size:18px"><strong>Raw Binary Configuration Example</strong></span></h3>
<pre>IConfiguration binaryConfig = Configurations.newBinaryConfig(plugin.getDataFolder(), "fileName");
IConfiguration binarySubConfig = binaryConfig.getSubSection("sub_section_name");
binarySubConfig.setString("key", "value");
binarySubConfig.setInteger("more_sub_section.keyInt", 42);
binaryConfig.save();

binaryConfig.reload();
String value = binaryConfig.getString("sub_section_name.key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-7"><span style="font-size:18px"><strong>CSV Configuration Example</strong></span></h3>
<pre>IFlatCSVConfiguration csvConfig = FlatConfigurations.newCSVConfig(plugin.getDataFolder(), "fileName");
csvConfig.setString("key", "value");
csvConfig.setInteger("not_a_section.keyInt", 42);
csvConfig.save();

csvConfig.reload();
String value = csvConfig.getString("key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-8"><span style="font-size:18px"><strong>Java Properties&nbsp;Configuration Example</strong></span></h3>
<pre>IFlatPropertiesConfiguration propConfig = FlatConfigurations.newPropertiesConfig(plugin.getDataFolder(), "fileName");
propConfig.setString("key", "value");
propConfig.setInteger("not_a_section.keyInt", 42);
propConfig.save();

propConfig.reload();
String value = propConfig.getString("key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-9"><span style="font-size:18px"><strong>MySQL Configuration Example</strong></span></h3>
<pre>IMySQLConfiguration sqliteConfig = Configurations.newMySQLConfig("127.0.0.1", 3306, "tableName", "username", "password");
IConfiguration mysqlSubConfig = mysqlConfig.getSubSection("sub_section_name");
mysqlSubConfig.setString("key", "value");
mysqlSubConfig.setInteger("more_sub_section.keyInt", 42);
mysqlConfig.save();

mysqlConfig.reload();
String value = mysqlConfig.getString("sub_section_name.key");</pre>
<p>&nbsp;</p>
<h3 id="title-3-10"><span style="font-size:18px"><strong>Flat MySQL Configuration Example</strong></span></h3>
<pre>IFlatMySQLConfiguration mysqlConfig = FlatConfigurations.newFlatMySQLConfig("127.0.0.1", 3306, "tableName", "username", "password");
mysqlConfig.setString("key", "value");
mysqlConfig.setInteger("not_a_section.keyInt", 42);
mysqlConfig.save();

mysqlConfig.reload();
String value = mysqlConfig.getString("key");</pre>
<p>&nbsp;</p>
<hr>
<p>&nbsp;</p>
<h2 id="title-4"><span style="font-size:36px"><strong>Supported formats</strong></span></h2>
<p>&nbsp;</p>
<h3 id="title-4-1"><strong><span style="font-size:18px">• YAML</span></strong> <span style="font-size:14px"><em>(Bukkit's default configuration format)</em></span></h3>
<h3 id="title-4-2"><strong><span style="font-size:18px">• NBT</span></strong> <span style="font-size:14px"><em>(Mojang's .dat files)</em></span></h3>
<h3 id="title-4-3"><strong><span style="font-size:18px">• JSON</span></strong> <span style="font-size:14px"><em>(<span style="text-decoration:underline">J</span>ava<span style="text-decoration:underline">S</span>cript <span style="text-decoration:underline">O</span>bject <span style="text-decoration:underline">N</span>otation)</em></span></h3>
<h3 id="title-4-4"><strong><span style="font-size:18px">• SQLite</span></strong> <span style="font-size:14px"><em>(A file-based database)</em></span></h3>
<h3 id="title-4-5"><strong><span style="font-size:18px">• Flat SQLite</span></strong> <span style="font-size:14px"><em>(SQLite without sub-configurations)</em></span></h3>
<h3 id="title-4-6"><strong><span style="font-size:18px">• Raw Binary</span></strong> <span style="font-size:14px"><em>(Objects serialized as binary)</em></span></h3>
<h3 id="title-4-7"><strong><span style="font-size:18px">• CSV</span></strong>&nbsp;<span style="font-size:14px"><em>(<span style="text-decoration:underline">C</span>omma&nbsp;<span style="text-decoration:underline">S</span>eparated&nbsp;<span style="text-decoration:underline">V</span>alues)</em></span></h3>
<h3 id="title-4-8"><em><strong><span style="font-size:18px">• </span></strong></em><strong><span style="font-size:18px">Java&nbsp;</span></strong><strong><span style="font-size:18px">Properties</span></strong><em>&nbsp;<span style="font-size:14px">(.properties and&nbsp;.lang files)</span></em></h3>
<h3 id="title-4-9"><strong><span style="font-size:18px">• MySQL</span></strong>&nbsp;<span style="font-size:14px"><em>(A regular remote database)</em></span></h3>
<h3 id="title-4-10"><strong><span style="font-size:18px">• Flat MySQL</span></strong>&nbsp;<span style="font-size:14px"><em>(MySQL without sub-configurations)</em></span></h3>
<p>&nbsp;</p>
<p>If you would like to see any other formats, please suggest them&nbsp;in the comments! We would be glad to help you support these.</p>
            </div>