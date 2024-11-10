<h1>Cloud Wiki</h1>

<h2>Overview</h2>

<p><strong>Cloud</strong> is a simplified programming language designed to make Minecraft plugin development accessible to everyone. Whether you’re a beginner who is just getting started with coding or an experienced developer looking for a simpler way to create plugins, Cloud simplifies the process of writing, compiling, and deploying Minecraft plugins.</p>

<h3>What is Cloud?</h3>

<p><strong>Cloud</strong> is an easy-to-use language that allows you to write Minecraft plugins without getting lost in complex Java syntax. The language is designed with beginners in mind, making plugin development quick and approachable. With Cloud, you can:</p>

<ul>
  <li>Create Minecraft plugins using simple syntax.</li>
  <li>Convert your Cloud code into fully functional Java code for Minecraft servers.</li>
  <li>Leverage powerful Minecraft plugin features like world manipulation, event handling, and more, all with minimal coding effort.</li>
</ul>

<h3>Features</h3>

<ul>
  <li><strong>Beginner-Friendly</strong>: Simple and intuitive syntax that removes Java’s complexity.</li>
  <li><strong>Full Minecraft Plugin Support</strong>: Cloud can handle all the major plugin functions, including spawning entities, sending messages, and more.</li>
  <li><strong>Automatic Java Compilation</strong>: Your Cloud code is automatically converted into Java code that can be used in Minecraft.</li>
  <li><strong>Expandable</strong>: Cloud is still evolving, and new features and improvements are regularly added.</li>
  <li><strong>Open-Source</strong>: Community-driven, meaning anyone can contribute to the language’s growth and improvement.</li>
</ul>

<h2>Getting Started</h2>

<h3>Prerequisites</h3>

<p>Before you can start writing Cloud code, make sure you have the following:</p>

<ul>
  <li><strong>Java 8 or higher</strong>: Cloud uses Java to compile the final output. Ensure you have the correct Java version installed.</li>
  <li><strong>Minecraft Server</strong>: A Minecraft server where you can deploy your plugins. Cloud-generated plugins are compatible with Minecraft servers running on Paper or Spigot.</li>
  <li><strong>Git</strong>: If you plan to contribute or clone the repository locally, make sure you have Git installed.</li>
</ul>

<h3>Installation</h3>

<ol>
  <li><strong>Clone the Repository</strong>:<br>
    Clone the Cloud repository to your local machine by running:
    <pre><code>git clone https://github.com/YourUsername/cloud-language.git</code></pre>
  </li>
  <li><strong>Navigate to the Cloud Folder</strong>:<br>
    Once the repository is cloned, navigate to the folder containing the <code>cloud_language</code> directory.</li>
  <li><strong>Write Your Cloud Code</strong>:<br>
    In the <code>cloud_code</code> folder, start creating your Cloud plugin code. You can write simple Cloud code, which will later be compiled into Java.</li>
  <li><strong>Compile Your Cloud Code</strong>:<br>
    Use the built-in compiler to convert your Cloud code into Java. Once compiled, the output will be saved in the <code>java_output</code> folder as a <code>.java</code> file.</li>
  <li><strong>Deploy to Minecraft</strong>:<br>
    After compilation, copy the Java file into your plugin folder on your Minecraft server. You can then load your plugin as you would with any other Java-based plugin.</li>
</ol>

<h3>Example Cloud Code</h3>

<p>Here’s an example of Cloud code that spawns a zombie and sends a message to the player:</p>

<pre><code>
spawnZombie()
sendMessage(player, "A Zombie has been spawned!")
</code></pre>

<p>After compiling, this will generate Java code similar to:</p>

<pre><code>
world.spawnEntity(location, EntityType.ZOMBIE);
player.sendMessage("A Zombie has been spawned!");
</code></pre>

<h2>How to Use Cloud</h2>

<h3>Writing Cloud Code</h3>

<p>Cloud code consists of simple, human-readable commands. Here are some of the common commands and their Cloud syntax:</p>

<ul>
  <li><strong>Spawn Mobs</strong>:
    <ul>
      <li><code>spawnZombie()</code>: Spawns a Zombie.</li>
      <li><code>spawnSkeleton()</code>: Spawns a Skeleton.</li>
    </ul>
  </li>

  <li><strong>Send Messages</strong>:
    <ul>
      <li><code>sendMessage(player, "Your message here")</code>: Sends a message to a player.</li>
    </ul>
  </li>

  <li><strong>Manipulate Blocks</strong>:
    <ul>
      <li><code>setBlock(x, y, z, "stone")</code>: Sets a block at the coordinates <code>(x, y, z)</code> to stone.</li>
    </ul>
  </li>

  <li><strong>Give Items</strong>:
    <ul>
      <li><code>giveItem(player, "diamond_sword")</code>: Gives the player a diamond sword.</li>
    </ul>
  </li>
</ul>

<h3>Compiling Cloud Code to Java</h3>

<p>Once you've written your Cloud code, you can compile it by running the <strong>compiler</strong> (which is included in the repository). This will take the code in your <code>cloud_code</code> folder and output a <code>.java</code> file in the <code>java_output</code> folder. This Java file is ready to be used as a Minecraft plugin.</p>

<h3>Deploying Your Plugin</h3>

<p>After the compilation process, follow these steps to deploy your plugin:</p>

<ol>
  <li>Navigate to the <code>java_output</code> folder and find your compiled Java file.</li>
  <li>Move the <code>.java</code> file into the plugins folder of your Minecraft server.</li>
  <li>Restart your server, and your new plugin will be active!</li>
</ol>

<h3>Example Use Case</h3>

<p>Let’s say you want to create a simple plugin that spawns a Zombie and gives a message to the player:</p>

<strong>Cloud Code</strong>
<pre><code>
spawnZombie()
sendMessage(player, "A Zombie has been spawned!")
</code></pre>

<p>After compiling this Cloud code, you’ll get Java code that looks like this:</p>

<strong>Java Code</strong>
<pre><code>
world.spawnEntity(location, EntityType.ZOMBIE);
player.sendMessage("A Zombie has been spawned!");
</code></pre>

<p>This Java code will then run on the Minecraft server, spawning a Zombie and sending a message to the player when triggered.</p>

<h2>How You Can Contribute</h2>

<p><strong>Cloud</strong> is an open-source project, and we welcome contributions from developers like you! Here are some ways you can help:</p>

<h3>Report Bugs</h3>

<p>If you find a bug, report it in the <strong>Issues</strong> section of the repository. Be sure to provide a description of the problem and any steps to reproduce it.</p>

<h3>Suggest Features</h3>

<p>Have an idea for a new feature or improvement? Let us know! We’re always looking to expand Cloud’s functionality and make it even easier to use.</p>

<h3>Contribute Code</h3>

<p>If you’re a developer, feel free to fork the repository, make changes, and submit pull requests. Here’s a simple guide on how to contribute code:</p>

<ol>
  <li>Fork the repository.</li>
  <li>Create a new branch for your feature or bug fix.</li>
  <li>Make your changes in the codebase.</li>
  <li>Write tests for your changes (if applicable).</li>
  <li>Submit a pull request with a detailed description of your changes.</li>
</ol>

<h3>Help with Documentation</h3>

<p><strong>Cloud</strong> is a growing language, and we need more tutorials, guides, and examples. If you’re good at writing, feel free to contribute to the documentation and make it easier for others to learn.</p>

<h2>Future Goals for Cloud</h2>

<p>We have big plans for Cloud! Here’s what we’re aiming for:</p>

<ul>
  <li><strong>Full Minecraft Feature Support</strong>: Expand Cloud’s syntax to support all Java plugin functions for Minecraft, from complex events to custom item types.</li>
  <li><strong>Improved Compilation</strong>: Improve the Cloud-to-Java compilation process for better performance and reliability.</li>
  <li><strong>Community Expansion</strong>: We want Cloud to be a community-driven project. The more people involved, the better the language will become.</li>
</ul>

<h2>License</h2>

<p><strong>Cloud</strong> is released under the <strong>MIT License</strong>. You can freely use, modify, and distribute it as long as you include the original license and disclaimers in any derivative works.</p>
