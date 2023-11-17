
<p><a href="#h.2g9dbv9p60zz">Contents</a></p>
<p><a href="#h.8g9twrmgp8z5"><strong>Introduction</a></p>
<p><span><a href="#h.1g9uxf4d8up5">&emsp;What is Olympus?</a></span></p>
<p><span><a href="#h.zdfvds">&emsp;The Team</a></span></p>
<p class="c7"><span class="c9"><a class="c0" href="#h.o1xwmb0kirr"><strong>Basics</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.5lt2ev23qty3">&emsp;Installing Olympus</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.mw9xlsdvulo1">&emsp;Running Olympus</a></span></p>
<p class="c7"><span class="c9"><a class="c0" href="#h.s9sp4qrqh6vx"><strong>User Interface</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.leaska7pf04d">&emsp;Overview</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.7shmhu1ulmga">&emsp;Selected unit Information</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.yv8jl1alnn1m">&emsp;Selected Units Window</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.2pugfzw5l478">&emsp;Unit Status Window</a></span></p>
<p class="c7 c25"><span class="c9"><a class="c0" href="#h.xl91bkoxfl5">&emsp;Selected Unit</a></span></p>
<p class="c7"><span class="c9"><a class="c0" href="#h.r9oflzi5nrn3"><strong>Using the Map</a></span></p>
<p class="c7"><span class="c9"><a class="c0" href="#h.r9oflzi5nrn2"><strong>Spawning Units</a></span></p>
<hr style="page-break-before:always;display:none;"><p class="c1 c10"><span class="c4"></span></p>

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
		
<h1 class="c13" id="h.o1xwmb0kirr"><span class="c21">Basics</span></h1>
<h2 class="c6" id="h.5lt2ev23qty3"><span class="c5">Installing Olympus</span></h2>
<a id="t.e22a6bb5b4cf375c1c28348ea301ccf4af81753c"></a><a id="t.0"></a>
<table><tr>
	<td><p><strong>Client</p></td>
		<td><p><strong>Server</p></td></tr>
<tr><td><p>Run the installer</p></td>
		<td><p>Run the installer on the server</p></td></tr></table>
<h2 class="c6" id="h.mw9xlsdvulo1"><span class="c5">Running Olympus</span></h2><p class="c1"><span class="c4">Once you have installed Olympus it will run whenever you are playing a single player mission, or hosting a server via the DCS client.<br> To control the action, open the Olympus client via the icon on your desktop</span></p><p class="c8"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 119.00px; height: 166.00px;"><img alt="Icon as seen on a desktop" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/4c8496ce-f97f-4746-8e9b-b1fb8566f32b" style="width: 119.00px; height: 166.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title="DCS Olympus Icon"></span></p><p class="c1"><span class="c4">This will open the client and it will automatically connect to your game.<br> If you are playing on a dedicated server, open a browser of your choice (except Internet Explorer) and in the URL bar enter the IP of the server followed by &ldquo;:3000&rdquo;. For example 192.168.1.1:3000<br>You will see the same user interface as you would see if you had started the Olympus client, and be able to control the game on the dedicated server.</p>
<h1 class="c13" id="h.s9sp4qrqh6vx"><span class="c21">User Interface</span></h1>
	<p>We have done our best to make the user interface (UI) as easy to understand as possible. Let&rsquo;s take a look at the overview.</p>
	<h2 class="c6" id="h.leaska7pf04d"><span class="c5">Overview</span></h2>
		<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/2713737b-9720-4c8a-860c-4aa790e29493" style="width: 1026.94px; height: 516.88px; "></p>
		<p><strong>Map Source</strong>&nbsp; - Allows you to change how the map tiles look. Like switching between satellite and map mode in Google Maps. Different map sources have different looks and max zoom levels, so see what works best for you.</span></p>
		<p class="c1 c3"><span class="c14"><strong>Show/hide options</strong>&nbsp;- Allows you to select what is displayed on the map. You can toggle air units, ground units, air defence units, threat rings, naval units, and the 3 coalitions via these options.</span></p>
		<p <span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 611.09px; height: 47.88px;"<img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/c2814dda-c6c0-4fc1-9eb9-b668e9b4eb06" style="width: 620.56px; height: 47.88px; margin-left: -4.74px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
		<p <span class="c14"><strong>Airfields</strong> </span><span class="c4">- Every airfield in the area is shown with an airfield symbol, the colour of the symbol shows you which side the field belongs to, grey for neutral, blue for blue, and red for red. This is live and will change if the field is overtaken in DCS.</span></p>
		<p class="c8 c3"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 67.76px; height: 75.62px;"<img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/21485789-7464-44ee-bc01-a90f17ffc721" style="width: 68.05px; height: 75.62px; margin-left: -0.15px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 70.00px; height: 75.00px;">
		<img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/c2a94450-e5f5-45f1-8757-2e23b039ad8c" style="width: 70.00px; height: 75.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 70.93px; height: 74.31px;">
		<img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/c61b41a8-3680-4d67-b576-a75509b6dbe5" style="width: 70.93px; height: 74.31px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
		<p class="c1 c3"><span class="c14"><strong>Cursor Location Info</span><span class="c4">&nbsp;- This shows the location information of the mouse cursor in a variety of formats. From top to bottom we see the bearing/range from the place marker you have set (ctrl+LMB). Bearing/range from the selected unit to cursor. Bearing/Range from blue and then red bullseye to cursor. And finally the lat/long coordinates of the cursor in DD&deg;MM&rsquo;SS.SS format.</span></p>
		<p class="c8 c3"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 143.15px; height: 201.38px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/a169dbab-4aa7-494f-957a-8920fb8b4721" style="width: 143.15px; height: 201.45px; margin-left: 0.00px; margin-top: -0.03px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
		<p class="c1 c3"><span class="c14"><strong>Connection Status</strong> </span><span class="c4">- This will show whether or not you have successfully connected to the server in question. This will work even if the server is paused, however, you cannot affect the game while it is paused.</span></p>
		<p>		<img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/09e03cd2-eae8-4b5b-ace8-808d093bb0b1" style="width: 247.00px; height: 56.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 242.00px; height: 55.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/f82669ad-ed86-4385-812c-ca9296a4983c" style="width: 242.00px; height: 55.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p><p class="c1 c3 c10"><span class="c4"></span></p><p class="c1 c3 c10"><span class="c4"></span></p><h2 class="c6 c3" id="h.7shmhu1ulmga"><span class="c5">Selected unit Information</span></h2><p class="c1 c3"><span class="c4">When we select a unit we will see further information and options</span></p><p class="c1 c3"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 1070.03px; height: 534.30px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/468405ac-7615-4345-9a84-5a7ed29eb064" style="width: 1070.03px; height: 534.30px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p><h2 class="c6 c3" id="h.ppp37ry04hug"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 1070.00px; height: 532.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/468405ac-7615-4345-9a84-5a7ed29eb064.png" style="width: 1070.00px; height: 532.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span><span class="c5">Selected Units Window</span></h2>
<p class="c1"><span class="c4">This window allows you to control the unit&rsquo;s parameters and settings</span></p>
<p class="c1 c10"><span class="c4"></span></p>
<a id="t.864f4107c4e214d37610545038a6650cf7afbe8a"></a><a id="t.1"></a>
<table class="c11">
<tr class="c17">
	<td class="c23" colspan="1" rowspan="1">
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 302.00px; height: 104.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/84804452-b9f5-4e26-9e93-e0ffd8f85e50" style="width: 302.00px; height: 104.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></td>
	<td class="c16" colspan="1" rowspan="1">
		<p class="c2"><span class="c14"><strong>Selected Unit/s Name</strong></span></p></td></tr>
<tr class="c17">
	<td class="c23" colspan="1" rowspan="1">
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 302.00px; height: 104.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/62612627-0d64-4137-9d6c-043364019dc5" style="width: 302.00px; height: 104.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></td>
	<td class="c16" colspan="1" rowspan="1">
		<p class="c2"><span class="c14"><strong>Flight Controls</strong></span></p>
		<p>Shows the instructed ground speed and above sea level altitude for the selected unit.<br>Note this may be different to the unit/s actual speed and altitude.
		<br>This will grey out if multiple units are selected with differing instructed parameters</p></td></tr>
<tr class="c17">
	<td class="c23" colspan="1" rowspan="1">
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 302.00px; height: 104.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/80151289-5846-4deb-a028-c7ccbaf41d1e" style="width: 302.00px; height: 104.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></td>
	<td class="c16" colspan="1" rowspan="1">
		<p><strong>Rules of Engagement(RoE)</strong></p>
		<p>Shows the ways in which the unit will attack other units. The RoE options are:</p>
		<p>Hold&nbsp;- Never fire<br>
		Return&nbsp;- Attack if attacked<br>
		Designated&nbsp;(default)- Attack only unit designated by user<br>
		Free&nbsp;- Attack opposing coalition units at will</p></td></tr>
<tr class="c17">
	<td class="c23" colspan="1" rowspan="1">
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 302.00px; height: 104.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/e9028164-d68b-43db-ae49-3186ec1086a1" style="width: 302.00px; height: 104.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></td>
	<td class="c16" colspan="1" rowspan="1">
		<p class="c2"><strong><span class="c19 c14">Reaction to Threat</span></strong></p>
		<p class="c2"><span class="c4">Shows the ways in which the unit will behave when threatened.The options are:</span></p>
		<p>None&nbsp;- No reaction to threat<br>
		Passive&nbsp;- Unit will not deviate, and will attempt to use countermeasures to defeat missiles. Unit may make last ditch evasion attempts.<br>
		Evade&nbsp;(default) - Unit will attempt to evade missiles as soon as it detects them</p></td></tr>
<tr class="c17">
	<td class="c23" colspan="1" rowspan="1">
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 302.00px; height: 104.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/b74727d0-5472-46d3-8b8a-64be62293bc2" style="width: 302.00px; height: 104.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></td><td class="c16" colspan="1" rowspan="1">
		<p class="c2"><strong><span class="c19 c14">Delete Unit</span></strong></p>
		<p class="c2"><span class="c4">Will delete the selected Unit from the game</span></p>
		<p class="c2"><span style="color:blue"><strong><em>Caution: using this on human or non-Olympus created units will cause units to explode.</em></span></p></td></tr>
<tr class="c17">
	<td class="c23" colspan="1" rowspan="1">
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 302.00px; height: 104.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/4c4f5bdc-9420-4207-a70c-eb75ba9c4e2b" style="width: 302.00px; height: 104.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
		<p class="c15"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 280.87px; height: 224.69px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/3bf3a9ae-64cf-414a-aa5d-42dc43efbfea" style="width: 289.44px; height: 224.69px; margin-left: -4.28px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p></td>
	<td class="c16" colspan="1" rowspan="1">
		<p class="c2"><strong><span class="c14 c19">Further settings</span></strong></p>
		<p class="c2"><span class="c4">Further settings allow you to set an A/A (air to air) TACAN, Radio frequency, and change the unit&rsquo;s callsign.</span></p>
		<p class="c2 c10"><span class="c4"></span></p>
		<p class="c2"><span class="c14">If</span><span class="c4">&nbsp;the unit is tanker capable you will see a checkbox for &ldquo;operate of AAR tanker&rdquo;. If this box is ticked then this unit will be available for human and AI AAR (air to air refuelling). More info on this later.</span></p></td></tr></table>

<p class="c1 c3 c10"><span class="c4"></span></p>
<h2 class="c6 c3" id="h.2pugfzw5l478"><span class="c5">Unit Status Window</span></h2>
<p class="c1"><span class="c4">This window displays information about the selected unit</span></p>
<p class="c1"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 798.00px; height: 337.00px;"><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/da4b29e7-a64a-40a3-b9bd-171ea65fde05" style="width: 798.00px; height: 337.00px; margin-left: 0.00px; margin-top: 0.00px; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px);" title=""></span></p>
<p class="c1"><span style="overflow: hidden; display: inline-block; margin: 0.00px 0.00px; border: 0.00px solid #000000; transform: rotate(0.00rad) translateZ(0px); -webkit-transform: rotate(0.00rad) translateZ(0px); width: 798.00px; height: 336.00px;">
<p class="c1 c3"><span class="c14"><strong>Name/Type/Controller</span><span class="c4">&nbsp;- The unit&rsquo;s name, the name of the type of unit, and whether it is an Olympus created unit that you can control (AI Controlled), or not (Human Controlled). Human Controlled applies to any unit not created by Olympus, so a player and a mission spawned unit will both report as Human Controlled</span></p>
<p class="c1 c3"><span class="c14"><strong>Current Instruction</span><span class="c4">&nbsp;- What the unit is doing at this time. Idle means no instruction and an air unit will fly in an orbit. A Ground unit will remain stationary. Other statuses should be self explanatory. Such as &ldquo;following [unit name]&rdquo;, attacking [unit name], &ldquo;landing&rdquo;.</span></p><p class="c1 c3"><span class="c14"><strong>Unit Type Icon</span><span class="c4">&nbsp;- a pictorial representation of the unit</span></p><p class="c1 c3"><span class="c14"><strong>Fuel Remaining</span><span class="c4">&nbsp;- Fuel on board the unit as a percentage of its internal fuel. A unit with external fuel tanks could report 120% fuel, for example.</span></p><p class="c1 c3"><span class="c14"><strong>Weapons Remaining</span><span>&nbsp;- A tally of what type, and quantity, or ordnance available to the unit.</span><hr style="page-break-before:always;display:none;"></p>
<h2 class="c3 c6" id="h.xl91bkoxfl5"><span class="c5">Selected Unit</span></h2>
<p class="c1"><span class="c4">The selected unit will have a pale halo around it to show that it has been selected. You will see useful information around the icon, some of which will appear on non selected units as well. Hovering over a unit icon will also display the full icon info.</span></p>
<p><img alt="" src="https://github.com/Pax1601/DCSOlympus/assets/91024799/64a06070-ae8a-4c15-bc40-3bbb641b745d" style="width: 647.00px; height: 308.00px; "></p>
<p class="c1 c3"><p class="c1 c3"><span class="c14"><strong>Action Icon</span><span class="c4">&nbsp;- Shows an icon to let you know at a glance what that unit is doing. The cycling icon seen here is the idle icon. This unit is orbiting awaiting instruction</span></p>
<p class="c1 c3"><span class="c14"><strong>Selection Halo</span><span class="c4">&nbsp;- A pale coloured circle around the icon to indicate selection</span></p>
<p class="c1 c3"><span class="c14"><strong>Velocity Vector</span><span class="c4">&nbsp;- The azimuth of the line shows what direction the unit is moving in, and the length of the icon grows with increase in speed.</span></p>
<p class="c1 c3"><span class="c14"><strong>Fuel Gauge</span><span class="c4">&nbsp;- A blue bar with a white background which is a simple representation of the unit&rsquo;s fuel state. The more blue bar, the more fuel</span></p>
<p class="c1 c3"><span class="c14"><strong>Weapon Dots</span><span class="c4">&nbsp;- Shows the unit&rsquo;s weapon state. The dots from left to right show the presence of Fox 1s (e.g. AIM-7), Fox 2s (e.g. AIM-9), Fox 3s (e.g. AIM-120), Gun/other. A white dot means no weapon of that type, a filled dot means some weapons of that type.</span></p>
<p class="c1 c3"><span class="c14"><strong>Ground Speed</span><span class="c4">&nbsp;- Shows the unit&rsquo;s ground speed.</span></p>
<p class="c1 c3"><span class="c14"><strong>Altitude</span><span class="c4">&nbsp;- Shows the units altitude above sea level in thousands of feet.</span></p>
<h1 id="h.r9oflzi5nrn3">Using the Map</h1>
	<p>Interacting with the map can be done in the following ways:</p>
	<p>The keyboard arrow keys - scroll the map in 2 axis<br>Mouse movement with left mouse button hold - scroll the map in 2 axis<br>Mouse movement with middle mouse button hold - scroll the map in 2 axis<br>Left mouse button click on the mini map - Snap to that location<br>Mouse scroll wheel forward/backwards - Increase/decrease map zoom<br>keyboard or numpad +/- - Increase/decrease map zoom level</p>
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