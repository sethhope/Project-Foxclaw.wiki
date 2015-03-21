<body>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=windows-1252">
	<TITLE></TITLE>
	<META NAME="GENERATOR" CONTENT="OpenOffice 4.1.1  (Win32)">
	<META NAME="AUTHOR" CONTENT="Seth Hope">
	<META NAME="CREATED" CONTENT="20150315;21521739">
	<META NAME="CHANGEDBY" CONTENT="Seth Hope">
	<META NAME="CHANGED" CONTENT="20150320;20532730">
	<STYLE TYPE="text/css">
	<!--
		@page { margin: 0.79in }
		P { margin-bottom: 0.08in }
		H1 { margin-bottom: 0.08in }
		H1.western { font-family: "Arial", sans-serif; font-size: 16pt }
		H1.cjk { font-family: "Microsoft YaHei"; font-size: 16pt }
		H1.ctl { font-family: "Mangal"; font-size: 16pt }
		H2 { margin-bottom: 0.08in }
		H2.western { font-family: "Arial", sans-serif; font-size: 14pt; font-style: italic }
		H2.cjk { font-family: "Microsoft YaHei"; font-size: 14pt; font-style: italic }
		H2.ctl { font-family: "Mangal"; font-size: 14pt; font-style: italic }
		TD P { margin-bottom: 0in }
		H3 { margin-bottom: 0.08in }
		H3.western { font-family: "Arial", sans-serif }
		H3.cjk { font-family: "Microsoft YaHei" }
		H3.ctl { font-family: "Mangal" }
		H4 { margin-bottom: 0.08in }
		H4.western { font-family: "Arial", sans-serif; font-size: 11pt; font-style: italic }
		H4.cjk { font-family: "Microsoft YaHei"; font-size: 11pt; font-style: italic }
		H4.ctl { font-family: "Mangal"; font-size: 11pt; font-style: italic }
	-->
	</STYLE>
</HEAD>

# Funcitons

<TABLE WIDTH=100% BORDER=1 BORDERCOLOR="#000000" CELLPADDING=4 CELLSPACING=0>
	<COL WIDTH=85*>
	<COL WIDTH=85*>
	<COL WIDTH=85*>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

## CLASS

		</TD>
		<TD WIDTH=33%>

## FUNCTION

		</TD>
		<TD WIDTH=33%>

## DESCRIPTION

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### Globals

		</TD>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">System_run(string filename,
			SCENE MainScene)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Runs
			the selected script under the current lua_State. Used for loading
			in function definitions and lua apis.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### SCENE

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:load(string filename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Loads (filename) into current
			scene</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:save(string filename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Saves current scene to
			(filename)</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:Objects()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the amount of objects in
			the current scene</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:RenderEffect(number
			effectID)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Renders (effectID) effect from
			&ldquo;Scripts/EffectsConfig/effect.xml&rdquo;</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:deltaTime()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the deltaTime</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:SLog(string
			info)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">prints
			(info) to the log</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:SNLog(string
			info, number data)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">prints
			&quot;info : data&quot; to log</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:SSLog(string
			info, string data)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">prints
			&quot;info : data&quot; to log</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:setDebug(number
			level(0-3))</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">sets
			the level of debug to (level)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:setPhysicsDebug(number
			on(0 or 1))</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Toggles physics debug</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addMesh(string
			filename, number x, number y, </SPAN></SPAN></FONT><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">number
			z, &nbsp;number rotx, number roty, number rotz, number scalex,
			number scaley, number scalez)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			mesh (filename) to the scene at the set pos, rot, and </SPAN></SPAN></FONT><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">scale.
			Returns mesh ID.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getMesh(number
			id)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">returns
			Mesh at (id)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addAnimatedMesh({SAME
			ARGUMENTS AS Scene:addMesh})</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			animated mesh (filename) to the scene set pos, rot, scale. Returns
			AnimatedMesh ID.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getAnimatedMesh(number
			id)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">returns
			AnimatedMesh at (id)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addParticle(number
			x, number y, number z, number xdir, number ydir, number zdir,
			number xscale, number yscale, number zscale, string filename)</SPAN></SPAN></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT COLOR="#333333">&nbsp;</FONT><FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			a particle system at (x, y, z) facing (xdir, ydir, zdir), with
			scale (xscale, yscale, zscale), using (filename) as the particle
			sprite. Returns ParticleSystem ID.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addEmpty(number
			x, number y, number z, number xrot, number yrot, number zrot,
			number xscale, number yscale, number zscale)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			an empty object at set location, rotation, and scale. Returns
			emptyobject id.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getEmpty(number
			id)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">returns
			EmptyObject at (id)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addCamera(number
			type(0-2))</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			a camera to the scene. TYPES: 1 = FPS camera, 2 = FREE camera, 3 =
			MAYA STYLE Focus camera</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getCamera()</SPAN></SPAN></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			the active camera</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addSound(string
			filename, number x, number y, number z, number loop(1 or 0))</SPAN></SPAN></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">adds
			and plays sound (filename)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getSound(number
			id)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">returns
			sound (id)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getKey(number
			EKEY_CODE)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			whether the key is depressed or not. For a list of key codes, look
			at the Irrlicht 1.8 documentation.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:createCharacter(number
			height, number width, number stairheight)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Creates a character physics
			controller of (height, width) and can climb stairs of height
			(stairheight)</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:modifyCharacter(string
			function, ...data...)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Modifies
			character data. Check table below for character funcitons.</SPAN></SPAN></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getCharacterData(string
			function)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">returns
			character data at (function). Check table below for character
			datapoints</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:moveCharacter(number
			x, number y, number z, number camdirx, number camdiry, &nbsp;number
			camdirz, number speed)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT COLOR="#333333">&nbsp;</FONT><FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Moves
			player in respect to the camera with multiplier (speed).</SPAN></SPAN></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:setSkydome(string
			filename)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the skydome image.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:removeObject(number
			id)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">removes
			object (id)</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:setTimeScale(number
			timescale (defaults to 0.004))</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">sets
			the physics timescale. Useful for faster or slower physics.</SPAN></SPAN></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:getTimeScale()</SPAN></SPAN></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">returns
			the current physics timescale.</SPAN></SPAN></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:getMouseButton()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the clicked mouse button</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:getMousePosition()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns X, Y mouse position</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addWindow(string title,
			x1, y1, x2, y2, GUI parent, string scriptFilename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds a window with (title) at
			(x1, y1) (x2, y2). Runs &ldquo;onClose()&rdquo; function in
			(scriptFilename) when the window is closed.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addSlider(number
			horizontal (0-1), number x1, number y1, number x2, number y2,
			number parentID, string scriptFilename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds a slider at (x1, y1, x2,
			y2). Runs &ldquo;onScroll(number pos)&rdquo; function within
			(scriptFilename). Returns the ID of the gui object.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Scene:addButton(string
			title, string mouseover, number x1, number y1, number x2, number
			y2, number parentID, string scriptFilename)</SPAN></SPAN></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			a button with text (title) and mouseover text of (mouseover) at
			(x1, y1, x2, y2). Runs the &quot;onClick()&quot; function in the
			script at (scriptFilename). Returns the ID of the gui object.</SPAN></SPAN></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addEditBox(string
			defaultText, number x1, number y1, number x2, number y2, number
			border (0-1), number parentID, string scriptFilename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds a text edit box at (x1, y1,
			x2, y2) with (defaultText) as it's starting value and a border if
			(border) is '1'. (scriptFilename) must contain the functions:
			&ldquo;onEnter(string text)&rdquo; which runs when text is
			submitted, &ldquo;onChange()&rdquo; which runs when the text is
			changed, and &ldquo;onMarkChange()&rdquo; when the highlighted
			region is changed. Returns the ID of the GUI object.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addText(string text,
			number x1, number y1, number x2, number y2, number parentID)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds (text) at (x1, y1, x2, y2).
			Returns the ID of the GUI object.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addListBox(number x1,
			number y1, number x2, number y2, number parentID, string
			scriptFilename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds a list box at (x1, y1, x2,
			y2). Runs &ldquo;onSelect(number selection)&rdquo; in
			(scriptFilename) on selection.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addListItem(string
			itemName, number parentList) </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds a list item named
			(itemName) to (parentList). Returns item ID within list.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:removeListItem(number
			listBox, number itemID)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Removes (itemID) from (listBox).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:addImage(number x1, number
			y1, number x2, number y2, string filename, number parentID)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds (filename) image to the GUI
			at (x1, y1, x2, y2). Returns the ID of the GUI object.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:clearGUI()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Removes all GUI objects on
			screen.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:setGUIColor(number r,
			number g, number b, number a)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the color of the GUI to (r,
			g, b, a).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:getGUIColor()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns (r, g, b, a).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:setGUIFont(string
			filename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets font to  (filename).
			Accepts bitmap fonts.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:getGUIObject(number guiID)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the GUI object at
			(guiID)</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:setMetaData(string key,
			string data)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets (key) to (data).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:getMetaData(string key)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the data at (key)</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:getMouseControl()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Disables mouse.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33% HEIGHT=22>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:giveMouseControl()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Enables mouse control (useful
			for GUI functions).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Scene:setGravity(number x,
			number y, number z)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the gravity vector to (x,
			y, z).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### OBJECT

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Object:getCollider()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the COLLIDER of the
			object.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:getPosition()</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			(x, y, z) position.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:getRotation()</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			(x, y, z) rotation.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:getScale()</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			(x, y, z) scale.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setPosition(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			position of Object.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setRotation(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			rotation of Object.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setScale(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			scale of Object.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:getName()</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			name of object.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setName(string
			name)</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the name of Object.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:getID()</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			the ID of Object,.</SPAN></SPAN></FONT></FONT></FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:addScript(SCENE
			MainScene, string filename)</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Attaches
			a script to an object. The script MUST contain a function &quot;init&quot;
			a funciton &quot;update&quot; and a function &quot;render&quot;.
			If it lacks any of these, the program will fail to run. </SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setMaterial(string
			materialType(see Material Types table))</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the material type of Object.</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setMaterialFlag(string
			flag(see Material Flags table), ...values...)</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the values of (flag).</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:setMaterialTexture(SCENE
			MainScene, number texture, string filename)</SPAN></SPAN></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			(texture) to (filename).</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Object:attachTo(OBJECT
			o)</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Attaches
			Object to (o).</SPAN></SPAN></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### MESH

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Mesh:addCollider(SCENE
			MainScene, string type (see types chart), number mass)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Creates
			a collider on Mesh of (type) and (mass).</SPAN></SPAN></FONT></FONT></FONT></FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Mesh:toObject()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			the OBJECT type of Mesh.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### ANIMATED MESH

		</TD>
		<TD WIDTH=33%>

### INHERITS ALL FUNCTIONS FROM MESH

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">AnimatedMesh:setFrameLoop(number
			first, number last)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the animation frame range of the current animation.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">AnimatedMesh:setSpeed(number
			fps)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the speed of the animation in Frames per Second.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### PARTICLE

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:setAge(number
			minAge, number maxAge)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the minimum and maximum age of particles.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:setColors(number
			r1, number g1, number b1, number a1, number r2, number g2, number
			b2, number a2)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the color tint of the particles as they progress through their
			age.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:setDirection(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the direciton in which the particles are emitted.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:setRate(number
			minRate, number maxRate)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the minimum and maximum rate of particle emissions.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:setSize(number
			minSize, &nbsp;number maxSize)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the minimum and maximum size of particles.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:addAffector(string
			affector (see affectors table))</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			an affector to the current particle system.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:addCollider(SCENE
			MainScene, string type (see OBJECT collider types table), number
			mass)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			a collider to the particle system</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Particle:toObject()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			OBJECT type of Particle.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### SOUND

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:load(string
			filename, number x, number y, number z, number loop(0-1))</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Loads
			sound (filename) and plays it at (x, y, z). If loop = 1, it will
			loop the track.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:stop()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Stops
			Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:isPlaying()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			1 if Sound is playing. Returns 0 otherwise.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:setVolume(number
			volume)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the volume of Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:setPosition(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the position of the sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:setDropoff(number
			minDistance, number maxDistance)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the dropoff of the sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:enableChorus(number
			wetDryMix, number depth, number feedback, number frequency)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Enables
			chorus effect on Sound</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:disableChorus()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Disables
			the chorus effect on Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:enableCompressor(number
			gain, number attack, number release)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Enables
			a compressor effect on Sound</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:disableCompressor()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Disables
			compressor effect on Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:enableDistortion(number
			gain, number edge, number PostEQCenterFreq, number
			PostEQBandwidth, number preLowPassCutoff)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Enables
			Distortion effect on Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:disableDistortion()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Disables
			distortion effect.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:enableEcho(number
			wetDryMix, number feedback, number leftDelay, number rightDelay,
			number PanDelay)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Enables
			Echo effect on Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:disableEcho()</SPAN></SPAN></FONT></FONT></FONT></FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Disables
			Echo Effect on Sound</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:enableReverb(number
			gain, number reverbMix, number reverbTime, number highFreqRTRatio)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Enables
			Reverb effect on Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sound:disableReverb()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Disables
			Reverb effect on Sound.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### EMPTY OBJECT

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">EmptyObject:addCollider(SCENE
			MainScene, string type(see Object Collider Types table), number
			mass)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			a collider to the EmptyObject of (type) and (mass)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">EmptyObject:toObject()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			OBJECT type of EmptyObject.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### CAMERA

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:setFOV(number
			fov)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the Field of View of the camera.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:getFOV()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			the Field of View of the camera</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:setClipping(number
			nearClipping, number farClipping)</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the near and far clipping distances.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:getClipping()</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Returns
			(nearClipping, farClipping).</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:setTarget(OBJECT
			target)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			camera target to (target)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:setAspect(number
			ratio)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the camera aspect ratio.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:setOffset(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Adds
			an offset value to the camera's position. Useful for FPS camera.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Camera:setPosition(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the camera position.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Camera:getPosition()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns (x, y, z) camera
			position.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

#### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Camera:setRotation(number x,
			number y, number z)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the rotation of the camera
			to (x, y, z).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Camera:attachTo(OBJECT o)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Attaches the camera to (o).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Camera:setUpVector(number x,
			number y, number z)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the upward vector of the
			camera to (x, y, z). Is (0, 1, 0) by default.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### LIGHT

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Light:setColor(number r, number
			g, number b, number a)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the light color to (r, g,
			b, a).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Light:getColor()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns (r, g, b, a) of the
			light color.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Light:setDropoff(number dropoff)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the dropoff of the light to
			(dropoff).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Light:setType(number type (0-2)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the type of the light to
			(type). 0=Point light, 1=Spot Light, and 2=Directional.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### TERRAIN

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:empty(number sizeX,
			number sizeY)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Initializes a flat terrain of
			size (sizeX, sizeY).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:load(string filename)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Loads a terrain from a
			monochrome image (filename).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:getHeight(number x,
			number y)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the height of the
			terrain at (x, y).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:setHeight(number x,
			number y, number height)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the height at (x, y) to
			(height).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:getSizeX()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the X width of the
			terrain.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:getSizeY()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Returns the Y width of the
			terrain.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Terrain:addCollider(<FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">SCENE
			MainScene, string type (see types chart), number mass)</SPAN></SPAN></FONT></FONT></FONT></FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Creates
			a collider on Terrain of (type) and (mass).</SPAN></SPAN></FONT></FONT></FONT></FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### COLLIDER

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Collider:setVelocity(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			velocity of Collider.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Collider:setAVelocity<FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">(number
			x, number y, number z)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			angular velocity of Collider.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Collider:setFriction(number
			friciton)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the friction of Collider</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Collider:setDamping(lDamping,
			aDamping)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the linear and angular damping of Collider.</SPAN></SPAN></FONT></FONT></FONT>
			</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Collider:setMass(number
			mass)</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif"><FONT COLOR="#333333"><FONT FACE="Helvetica Neue, Helvetica, Segoe UI, Arial, freesans, sans-serif"><FONT SIZE=3><SPAN STYLE="font-style: normal"><SPAN STYLE="font-weight: normal">Sets
			the mass of Collider.</SPAN></SPAN></FONT></FONT></FONT> </FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Collider:setLocal(number local
			(0-1))</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the coordinates to local if
			(local) = 1. Relative if (local) = 0.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Collider:addCentralForce(number
			x, number y, number z)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Applies a force of (x, y, z) to
			the center of mass.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Collider:addForce(number forceX,
			number forceY, number forceZ, number x, number y, number z) </FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Applies a force of (forceX,
			forceY, forceZ) to (x, y, z) position on Collider.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Collider:addTorque(number x,
			number y, number z)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Adds torque of (x, y, z) to the
			collider.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Collider:setState(string state)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Sets the state of the collider.
			Possible states are: &ldquo;ACTIVE&rdquo;, &ldquo;NO_DEACTIVATION&rdquo;,
			or &ldquo;SLEEPING&rdquo;.</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### GUI

		</TD>
		<TD WIDTH=33%>

		</TD>
		<TD WIDTH=33%>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">GUI:setText(string text)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Changes the text of the element
			to (text).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">GUI:setTitle(string text)</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Changes the title of the element
			to (text).</FONT>

		</TD>
	</TR>
	<TR VALIGN=TOP>
		<TD WIDTH=33%>

### 

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">GUI:removeElement()</FONT>

		</TD>
		<TD WIDTH=33%>

<FONT FACE="Arial, sans-serif">Removes current element.</FONT>

		</TD>
	</TR>
</TABLE>

<table align="left" border="1" cellpadding="1" cellspacing="1" style="width: 500px;">
	<caption>Character Functions</caption>
	<thead>
		<tr>
			<th scope="col">FUNCTION</th>
			<th scope="col">VALUES</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>jumpforce</td>
			<td>(number force)</td>
		</tr>
		<tr>
			<td>jumpheight</td>
			<td>(number height)</td>
		</tr>
		<tr>
			<td>maxslope</td>
			<td>(number slopeangle)</td>
		</tr>
		<tr>
			<td>jump</td>
			<td>(none)</td>
		</tr>
		<tr>
			<td>warp</td>
			<td>(number x, number y, number z)</td>
		</tr>
	</tbody>
</table>

&nbsp;


<table border="1" cellpadding="1" cellspacing="1" style="width: 500px;">
	<caption>Character Datapoints</caption>
	<thead>
		<tr>
			<th scope="col">Variables</th>
			<th scope="col">Returns</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>jump</td>
			<td>Returns 1 if player can jump</td>
		</tr>
		<tr>
			<td>onGround</td>
			<td>Returns 1 if player is on the ground</td>
		</tr>
		<tr>
			<td>maxslope</td>
			<td>Returns max slope angle</td>
		</tr>
		<tr>
			<td>posX</td>
			<td>Returns X position of character</td>
		</tr>
		<tr>
			<td>posY</td>
			<td>Returns Y position of character</td>
		</tr>
		<tr>
			<td>posZ</td>
			<td>Returns Z position of character</td>
		</tr>
	</tbody>
</table>

&nbsp;

<table border="1" cellpadding="1" cellspacing="1" style="width: 500px;">
	<caption>Mesh Collider Types</caption>
	<thead>
		<tr>
			<th scope="col">Collider Types</th>
			<th scope="col">Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>CUBE</td>
			<td>a basic bounding box collider</td>
		</tr>
		<tr>
			<td>SPHERE</td>
			<td>a basic Sphere collider</td>
		</tr>
		<tr>
			<td>MESH_CONVEXHULL</td>
			<td>Used for small solid meshs</td>
		</tr>
		<tr>
			<td>MESH_TRIMESH</td>
			<td>Used for large level meshes</td>
		</tr>
		<tr>
			<td>MESH_GIMPACT</td>
			<td>A more responsive version of MESH_TRIMESH</td>
		</tr>
	</tbody>
</table>

&nbsp;

<table border="1" cellpadding="1" cellspacing="1" style="width: 500px;">
	<caption>Object Collider Types</caption>
	<thead>
		<tr>
			<th scope="col">Collider Types</th>
			<th scope="col">Description</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>CUBE</td>
			<td>A basic bounding box collider</td>
		</tr>
		<tr>
			<td>SPHERE</td>
			<td>A basic sphere collider</td>
		</tr>
		<tr>
			<td>CAPSULE&nbsp;(EMPTYOBJECT ONLY)</td>
			<td>A basic capsule collider.</td>
		</tr>
	</tbody>
</table>

&nbsp;

<table align="left" border="1" cellpadding="1" cellspacing="1" style="width: 500px;">
	<caption>Material Types</caption>
	<thead>
		<tr>
			<th scope="col">Material Types</th>
			<th scope="col">Description/Requirements</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>solid</td>
			<td>A basic solid rendering</td>
		</tr>
		<tr>
			<td>solid2</td>
			<td>A basic 2 layer solid rendering. Use setMaterialTexture() to set the second layer.</td>
		</tr>
		<tr>
			<td>lightmap</td>
			<td>A lightmap rendering. Texture 1 is the main texture, Texture 2 is the lightmap</td>
		</tr>
		<tr>
			<td>lightmaplight</td>
			<td>Same as lightmap, but accepts dynamic lighting</td>
		</tr>
		<tr>
			<td>normalmap_solid</td>
			<td>A normalmapped solid. Texture 1 is the texture, Texture 2 is the normal map.</td>
		</tr>
		<tr>
			<td>parallax_solid</td>
			<td>Same as Normal mapped, but using a parallax method</td>
		</tr>
		<tr>
			<td>sphere_map</td>
			<td>Creates a reflective surface. Texture 1 is the spheremap texture.</td>
		</tr>
		<tr>
			<td>detail_map</td>
			<td>Creates a detailmapped surface. Useful for terrain rendering. Texture 1 is the main texture, Texture 2 is the detailmap texture</td>
		</tr>
		<tr>
			<td>spheremap2</td>
			<td>Creates a textured spheremap. Texture 1 is the main texture, Texture 2 is the spheremap texture.</td>
		</tr>
		<tr>
			<td>transparent_alpha</td>
			<td>IN PROGRESS</td>
		</tr>
		<tr>
			<td>transparent_alpha_fast</td>
			<td>IN PROGRESS</td>
		</tr>
		<tr>
			<td>transparent_add</td>
			<td>IN PROGRESS</td>
		</tr>
	</tbody>
</table>

&nbsp;


<table border="1" cellpadding="1" cellspacing="1" style="width: 500px;">
	<caption>Material Flags</caption>
	<thead>
		<tr>
			<th scope="col">Material Flags</th>
			<th scope="col">Values</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>wireframe</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>pointcloud</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>gouraud_shading</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>lighting</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>zbuffer</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>zwrite</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>backface_culling</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>frontface_culling</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>bilinear</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>trilinear</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>ansiotropic</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>fog</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>normalize_normals</td>
			<td>0 or 1</td>
		</tr>
		<tr>
			<td>antialias</td>
			<td>0 or 1</td>
		</tr>
	</tbody>
</table>

&nbsp;

</body>