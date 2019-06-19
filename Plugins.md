<ul>
<li><a href="#introduction">Introduction</a></li>
<li><a href="#plugin">What is a Plugin?</a></li>
<li><a href="#benefits">What are the benefits?</a></li>
<li><a href="#toolkit">What is MinerPluginToolkitV1 used for?</a></li>
<li><a href="#listOfPlugins">List of included plugins</a></li>
</ul>

<h1 id="introduction">Introduction</h1>
<p><a href="../tree/master-next/src/Miners">Miners folder</a> is home to all Plugins, Plugin interfaces and their helpers.</p>

<h1 id="plugin">What is a Plugin?</h1>
<p>A plugin is a module that connects with main program to bring additional features. In most cases we are talking about Miner Plugins, but there are also Background Service Plugins. We know integrated and external plugins.
Integrated ones come with the NHM distribution while external must be manually downloaded from plugin marketplace.</p>
<p>A plugin can be written by anyone with some knowledge of programming in C#.
<a href="../tree/master-next-documentation/src/Miners/Example">Here</a> is also an example of how to implement Miner Plugin by yourself.</p>
<p>Each plugin must have its Plugin file. In our case this is <a href="../tree/master-next-documentation/src/Miners/Example/ExamplePlugin.cs">ExamplePlugin</a>.
Miner plugins also have Miner file. Example of this file is <a href="../tree/master-next-documentation/src/Miners/Example/ExampleMiner.cs">ExampleMiner</a>.
These two files are backbone for any Miner Plugin, while Background Service Plugins need only Plugin file to operate correctly (see <a href="../tree/master-next/src/Miners/Ethlargement/EthlargementPlugin.cs">EthlargementPill</a> plugin for example).</p>

<h1 id="benefits">What are the benefits?</h1>
<ul>
<li>Plugin implementation allows easier tweaking for advanced users like changing ExtraLaunchParameters, SystemEnvironmentVariables and settings that are miner specific (some miners have special settings).</li>
<li>Adding the new miners or just updating old ones was never so easy, as now with the <a href="../tree/master-next/src/Miners/MinerPlugin">MinerPlugin</a> and the <a href="../tree/master-next/src/Miners/MinerPluginToolkitV1">MinerPluginToolkitV1</a>.</li>
</ul>

<h1 id="toolkit">What is MinerPluginToolkitV1 used for?</h1>
<p>Along the way you stumbled across <a href="../tree/master-next/src/Miners/MinerPluginToolkitV1">MinerPluginToolkitV1</a>. But what is its addition to MinerPlugin you would ask.</p>
<p>Miner plugin can be written completely without any use of MinerPluginToolkitV1, but there is a handfull of additional functionalities in it, causing that using it is recommended.
MinerPluginToolkitV1 allows developer to use Configs, Extra Launch Parameters, different interfaces and a lot of helper classes. It is also home to MinerBase, supporting all basic actions like Start/Stop mining, Start benchmarking, retreive data from API, create command line, etc.
To sum it all, the MinerPluginToolkitV1 is a project with helper functionalities that can be used to easly implement your plugin.</p>

<h2 id="listOfPlugins">List of Included Plugins</h2>

## Miner Plugins

### All devices

* [Xmr-Stak](https://github.com/nicehash/NiceHashMinerLegacy/wiki/Xmr-Stak)

### NVIDIA and AMD

* BMiner
* ClaymoreDual
* GMiner
* Phoenix

### NVIDIA

* CCMiner
* NBMiner
* T-Rex
* TTMiner

### AMD

* SGMiner
* TeamRedMiner

### CPU

* /

## Background Services

* Ethlargement Pill


