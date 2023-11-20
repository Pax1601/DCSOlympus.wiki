<!DOCTYPE html>
<html>
<body>
<p><a id="#h.2g9dbv9p60zz"><h1>Contents</a></h1></p>
<ul>
	<li><a href="#h.8g9twrmgp8z5"><strong>Introduction</a></li>
	<ul>
		<li><a href="#h.1g9uxf4d8up5">What is Olympus?</a></li>
		<li><a href="#h.zdfvds">The Team</a></li></ul>
<li><a href="#h.o1xwmb0kirr"><strong>Basics</a></li>
	<ul><li><a class="c0" href="#h.5lt2ev23qty3">Installing Olympus</a></li>
	<li> <a class="c0" href="#h.mw9xlsdvulo1">Running Olympus</a></li>
	</ul>
<li><a class="c0" href="#h.s9sp4qrqh6vx"><strong>User Interface</a></li>
	<ul>
	<li><a class="c0" href="#h.leaska7pf04d"> Overview</a></li>
	<li><a class="c0" href="#h.7shmhu1ulmga"> Selected unit Information</a></li>
	<li><a class="c0" href="#h.yv8jl1alnn1m"> Selected Units Window</a></li>
	<li><a class="c0" href="#h.2pugfzw5l478"> Unit Status Window</a></li>
	<li><a class="c0" href="#h.xl91bkoxfl5"> Selected Unit</a></li>
	</ul>
<li><a class="c0" href="#h.r9oflzi5nrn3"><strong>Using the Map</a></li>
<li><a class="c0" href="#h.r9oflzi5nrn2"><strong>Spawning Units</a></li>
</ul>
</p>

<h1 id="h.8g9twrmgp8z5">Introduction</h1>
<h2 class="c6" id="h.1g9uxf4d8up5"><span class="c5">What is Olympus?</span></h2>
<p class="c1"><span class="c4">Olympus is a program designed and created by a small group of people who love DCS. We felt there are ways of playing DCS that could be more fluid, and involve less use of Lua, and to open up mission making to a greater group of people.</span></p>
<p>This led to the creation of the Olympus program. A web based app that does a lot of the thinking for a mission, then simplifies it and tells DCS what to do. Thus removing the mission editor (almost) entirely from the process.<p>The user interface is key to this experience and we have done our best to make it clear and fun to use. We have leveraged the conventions many of you may have gotten used to via other real time strategy games as Olympus does turn DCS into a real time strategy. One in which a Game Master can create as complex a mission as they like, however they like, completely on the fly.<p> Using Olympus requires a human to play it "live" like a game master, it is not a tool for pre-game mission creation or planning. However it will work alongside any premade mission.</p>
<p class="c1 c10"><span class="c4"></span></p>
<h1 class="c13" id="h.zdfvds"><span class="c21">The Team</span></h1>
<table><tr>
	<td><p><strong>Veltro</p></td>
		<td><p>Project originator and lead programmer</p></td></tr>
	<td><p><strong>El Tonio</p></td>
		<td><p>Concept originator and programmer</p></td> </tr> 
	<tr><td><p><strong>Dogma</p></td>
		<td><p>Upside down UI Wizard</p></td></tr>
	<tr><td><p><strong>Peekaboo</p></td>
		<td><p>Programmer</p></td></tr>
	<tr><td><p><strong>Wirt</p></td>
		<td><p>Lua Consultant</p></td></tr>
	<tr><td><p><strong>Woods</p></td>
		<td><p>Programmer</p></td></tr>
	<tr><td><p><strong>Shredmetal</p></td>
		<td><p>Legal Eagle</p></td></tr>
	<tr><td><p><strong>Lovo</p></td>
		<td><p>Dog's Body</p></td></tr></table>
		
<h1 id="h.o1xwmb0kirr">Basics</h1>
<h2 id="h.5lt2ev23qty3">Installing Olympus</h2>
<a id="t.e22a6bb5b4cf375c1c28348ea301ccf4af81753c"></a><a id="t.0"></a>
<table><tr>
	<td><p><center><strong>Client</p></td>
		<td><p><center><strong>Server</p></td></tr>
<tr><td>
	<ol>
		<li>Download the latest release from the <a href="https://github.com/Pax1601/DCSOlympus/releases"> Github releases page </a></li>
				<li>Run the installer on your PC</li>
				<li>Configure the options via the installer</li></ol></td>
		<td>
			<ol>
				<li>Download the latest release from the <a href="https://github.com/Pax1601/DCSOlympus/releases"> Github releases page </a></li>
		<li>Run the installer on the server PC</li>
		<li>Configure the options via the installer</li>
		<li> Set the client passwords by editing the olympus.json* file located within the install folder</li>
		<li>Ensure you have port forwarded 3000 and 30000 TCP & UDP, or alter the olypmus.json* and forward those ports</li>
		<small> *Any changes to the olympus.json requires a restart of olympus and any mission running on the DCS server</small> </li></ol>
		</td></tr></table>


<h2 id="h.mw9xlsdvulo1">Running Olympus</h2>
	<p>Once you have installed Olympus it will run whenever you are playing a DCS local mission, or hosting a multiplayer server.
	<br> To control the action open the Olympus client via the icon on your desktop or start menu</p>
	<p>For a server, Olympus will run whenever the DCS server client is running a mission.
	<br> To control the action open the Olympus client via the icon on the server's desktop or start menu, or open a browser from any PC and input into the URL bar the server IP followed by the client port (default :3000)</p>
		<p><img alt="Icon as seen on a desktop" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/4c8496ce-f97f-4746-8e9b-b1fb8566f32b" title="DCS Olympus Icon"></p>
<p>This will open the client/connect to the server and load the login page.</p>

<h2>Logging into Olympus</h2>
<p>For both local and server instances the default password is "password". If you plan to run Olympus on a server you should ensure you change the passwords via the olympus.json file in the install folder, then restart the Olympus client and DCS mission.
<br> The username field allows the logs to show which user is performing which commands, there is no entry control. </p>
<p> You may notice there are redCommander and blueCommander passwords in the olympus.json also. This is for missions where you would like to pit human olympus players against one another. More details on this in the PvP mode section.</p>

<h1 id="h.s9sp4qrqh6vx">User Interface</h1>
	<p>We have done our best to make the user interface (UI) as easy to understand as possible. Let's take a look at the overview.</p>
	<h2 id="h.leaska7pf04d">Overview</h2>
	<p> <img alt="overview image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/f154431f-0c5e-4ca4-a637-7c4b3729d2d1" title="Olympus overview image"> </p>
		<p><h3>Map Options</h3>
		<h4>Map Tiles </h4> Found in the top left. Allows you to change how the map tiles look. Like switching between satellite and map mode in Google Maps. Different map sources have different looks and max zoom levels, so see what works best for you.</p>
		<p><img width="600" alt="image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/ddf28cf1-e09a-4998-a112-decd99a93cfb"></p>
		<h4>Map Options</h4> Allows you to select what information you want displayed on the map. </p>
	<p><img width="600" alt="image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/09f83f57-9d91-4850-8972-1dd782a71516">

<p><h3>Show/hide options</h3>Allows you to select what is displayed on the map. You can toggle human unit, DCS controlled units (as opposed to human or Olympus controlled), fixed wing air units, rotary wing air units, air defence units, naval units, ground units, airfield icons, and the 3 coalitions via these options.</p>
		<p> <img width="800" alt="image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/034d17aa-fca1-4f0c-b525-47057cc0785c"></p>

<p> <h3> Game Master Options </h3> This shows the status and options for Olympus game master and coalition commander modes. These are intended for two or more people to compete using DCS Olympus, and limit each side's visibility and ability so spawn certain units. More info in the PvP section</p>	
<p><img width="720" alt="image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/3962589e-949e-4d9c-877b-95ff0f715c5e"></p>		

<p> <h3>Airfields</h3> Every airfield in the area is shown with an airfield symbol, the colour of the symbol shows you which side the field belongs to, grey for neutral, blue for blue, and red for red. This is live and will change if the field is overtaken in DCS.</p>
<p> <img width="145" alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/21485789-7464-44ee-bc01-a90f17ffc721" title="Neutral base icon">
		<img width="150" alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/c2a94450-e5f5-45f1-8757-2e23b039ad8c" title="Blue base icon">
		<img width="153" alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/c61b41a8-3680-4d67-b576-a75509b6dbe5" title="Red base icon"></p>
		
<p><h3>Cursor Location Info</h3>This shows the location information of the mouse cursor in a variety of formats. From top to bottom we see:
<ul><li> The bearing/range from the place marker you have set (ctrl+LMB). <li>The bearing/range from the selected unit to cursor. <li> The bearing/Range from blue and then red bullseye to cursor. <li> And finally the lat/long/elevation  of the cursor in DD&deg;MM&rsquo;SS.SS format.<br>You can click this to cycle between MGRS and DD.DD</p> <p>
<img width="420" alt="image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/6931b4a8-9b2f-4a17-a69b-029e28e7bc7b"> </p>

<p><h3>Connection Status</h3>This will show whether or not you have successfully connected to the server in question. This will work even if the server is paused, however, you cannot affect the game while it is paused.<br> You will also see the Elapsed Time of the mission, which is how long the mission has been running.<br>You can click this to swap to Mission Time.</p>
		<p><img width="250" alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/e798e9d8-959a-4ffd-b720-b29e0003d9d1" title="Connected status"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/f82669ad-ed86-4385-812c-ca9296a4983c" title="No Connection Status"></p>
		
<p><h3 id="h.7shmhu1ulmga">Selected unit Information</h3>
			<p>When we select a unit we will see further information and options</p>
			<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/ef2e70a2-d28b-4160-bfd5-0fb74d1460bc" title="Selected Unit Example"></p>
			<h4>Selected Units Window</h4>
			<p>This window allows you to control the unit's parameters and settings</p>
<a id="t.864f4107c4e214d37610545038a6650cf7afbe8a"></a><a id="t.1"></a>
<table>
<tr>
	<td>
		<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/8dc319e6-5c8a-4078-b746-dc5bc10f8618" title=""></td>
	<td><p><strong>Selected Unit/s Name</strong><br>The type is also displayed</p></td>
	</tr>
<tr>
	<td><p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/5e2f7f9e-0221-452d-81bb-8cfb5dd9e69a" title=""></td>
	<td><p><strong>Flight Controls</strong><br>Shows the instructed speed and  altitude for the selected unit.<br>You can toggle between ASL and AGL, as well as CAS and GS.
		<br>This will grey out if multiple units are selected with differing instructed parameters.<br>You can also see the upper and lower limits of the speed and altitude scales.</p></td>
		</tr>
<tr>
	<td>
		<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/80151289-5846-4deb-a028-c7ccbaf41d1e" title=""></td>
	<td>
		<p><strong>Rules of Engagement(RoE)</strong></p>
		<p>Shows the ways in which the unit will attack other units. The RoE options are:</p>
		<p>Hold - Never fire<br>
		Return - Attack if attacked<br>
		Designated (default) - Attack only unit designated by user<br>
		Free - Attack opposing coalition units at will</p></td></tr>
<tr>
	<td colspan="1" rowspan="1">
		<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/20794ba3-116f-485f-ab84-0c18e04f618f" title=""></td>
	<td colspan="1" rowspan="1">
		<p><strong>Reaction to Threat</strong></p>
		<p>Shows the ways in which the unit will behave when threatened. The options are:</p>
		<p>None - No reaction to threat<br>
		Maneuver - Unit will not use counter measures, and will only attempt to kinematically avoid the threat. <br>
		Passive - Unit will not deviate, and will attempt to use countermeasures to defeat missiles. Unit may make last ditch evasion attempts.<br>
		Evade (default) - Unit will use all methods available to it to attempt to evade missiles as soon as it detects them</p></td></tr>
<tr>
	<td><p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/1efad12a-de6f-4f54-ad9f-ebfad0bb0738" title=""></td>
		<td>
		<p><strong>Delete Unit</strong></p>
		<p>Will open a drop down given options for removing the selected Unit from the game. <br>Delete here will dissapear the unit. The remain options will destroy the unit in an explosion(s) to create an effect.</p>
		<p><strong><em>Caution: You CAN do this to human players, they may not appreciate this.</em></p></td></tr>
<tr>
	<td>
		<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/3e881631-f3c7-40e5-83b6-0a9e920a9cb9" title=""></p>
		<p> <img width="208" alt="image" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/89d9cd2e-bb69-4a53-84f4-0ec7567eeaa5">
		<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/570ecb95-9f8a-40f7-bdd6-6d58c26a13f9" title=""></p></td>
	<td>
		<p><strong>Further settings</strong></p>
		<p>Further settings allow you to set an A/A (air to air) TACAN, Radio frequency, and change the unit's callsign.</p>
		<p>If the unit is tanker or AEW capable you will see a slider for "Enable Tanker" or "Enable Airborne Early Warning". If this is set to on then this unit will be available for human and AI AAR (air to air refuelling) or AI AEW. More info on this later.
		</p></td></tr></table>

<h3>Selected Unit</span></h3>
<p>The selected unit will have a pale halo around it to show that it has been selected. You will see useful information around the icon, some of which will appear on non selected units as well.<br> The Unit name appears to the left of the icon, and the unit type is seen within the icon. <br>The colour scheme reflects the coalition of the unit</p>
	<p><img width="450" alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/5ad33107-a20b-4f49-8c7d-270fe8c265b9"></p>
	<p><strong>Action Icon</strong> - Shown in the top left, this is an icon to let you know at a glance what that unit is doing. The cycling icon seen here is the idle icon. This unit is orbiting awaiting instruction</p>
	<p><strong>Selection Halo</strong> - A pale coloured circle around the icon to indicate selection</p>
	<p><strong>Velocity Vector</strong> - The azimuth of the line shows what direction the unit is moving in, and the length of the icon grows with increase in speed.</p>
	<p><strong>Fuel Gauge</strong> -  A blue bar with a white background which is a simple representation of the unit's fuel state. The more blue bar, the more fuel</p>
	<p><strong>Weapon Dots</strong> - Shows the unit's weapon state. The dots from left to right show the presence of Fox 1s (e.g. AIM-7), Fox 2s (e.g. AIM-9), Fox 3s (e.g. AIM-120), Gun/other. A white dot means no weapon of that type, a filled dot means some weapons of that type.</p>
	<p><strong>Ground Speed</strong> - Shows the unit's ground speed.</p>
	<p><strong>Flight Level</strong> - Shows the units altitude above sea level in hundreds of feet.</p>
	<p><strong>Detection Lines</strong> - Shows what other units the selected unit detects. Shown as a coloured dotted line emanating from the selected unit to the detected unit. This may be via RWR, IR, radar, and/or visually.

<h1 id="h.r9oflzi5nrn3">Using the Map</h1>
	<p>Interacting with the map can be done in the following ways:</p>
	<p><ul><li>The keyboard arrow keys - scroll the map in 2 axis<li>Mouse movement with left mouse button hold - scroll the map in 2 axis<li>Mouse movement with middle mouse button hold - scroll the map in 2 axis<li>Left mouse button click on the mini map - Snap to that location<li>Mouse scroll wheel forward/backwards - Increase/decrease map zoom<li>keyboard or numpad +/- - Increase/decrease map zoom level</ul></p>
<h1 id="h.r9oflzi5nrn2">Spawning Units</h1>
	<p>Spawning units in Olympus is quite simple. Perform a right click in an empty space to bring up the spawn menu. A aircraft spawned this way will be an airstart.</p>
	<p> You can also right click on an airfield and select "spawn" to open the spawn menu that will start an aircraft from parking hot.</p>
	<p><img alt="Spawn Menu" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/8ba7ccb2-221c-4c8d-a7e3-46456c8993c5" style="width: 508.00px; height: 531.00px;"></p>
	<p> <strong> Coaltion </P>
	<p>This is a three way toggle switch that will cycle between Red, Blue, and Neutral. While in one of those states, the units you spawn will be in that coalition. By default  the unit options are the same regardless of what coalition you choose.</p>
	<p><strong>Aircraft/Land Unit/Effect</p>
	<p>Selecting one of these options will allow the choices from those domains. E.g. click Land Unit and the drop down menus will consist of land units. The Effects menu is for options such as smoke.
	<p><strong>Aircraft Role/Type/Loadout</p>
	These are the three drop down menus that will allow you to specify what exactly you want to spawn.
	The Aircraft roles are CAS, CAP, AWACS, Transport, Reconnaissance, Strike, Tanker, and Drone. The Ground unit roles are Howitzer, IFV, MLRS, Radar, SAM, Structure, Tank, and Unarmed.</P>
	<p> Selecting a role will then populate the Type drop down with the units we think match that role. Selecting a Type will populate the Loadout drop down with a simple selection of common loadouts we have prepared for that unit.</p>
	<p><strong>Deploy Unit</p>
	<p>Once you are happy, press the Deploy Units button. The next chance Olympus gets it will place the unit as instructed.</P>
	<p><strong>Tips</p>
	<p>The spawn menu will remember the last unit spawned so to spawn another, or make minor changes, right click again.</p>
	<p> Selecting a unit/s and pressing ctrl+c then ctrl+v will copy and paste that unit where the cursor is positioned. This will work with multiple units as well but they do not keep their spacing, they will spawn very close to each other. Currently some ground units will result in a generic flanker airspawn when pasted.
</div></body></html>