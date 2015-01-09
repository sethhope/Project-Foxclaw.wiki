<body>

# GLOBALS

NOTE: These globals are only available in startup.lua!!! All other scripts will be lacking these globals.&nbsp;

## MainScene:

MainScene is the handle to access almost every feature of Project Foxclaw through lua, from object creation and modification, to running other scripts.

## CAM_X, CAM_Y, CAM_Z

This is a method for checking the position of the camera.

## CAM_ROT_X, CAM_ROT_Y, CAM_ROT_Z

Same as above, just for rotation.

## OBJECTS

This returns the number of objects currently in the scene. Useful for iterating through all objects for adding group modifiers.

## deltaTime

This is the time in milliseconds since the last update was run.

# OTHER GLOBALS

NOTE: These do not work in startup.lua! ONLY OTHER OBJECT SCRIPTS

## ParentObject

Returns the object that the script is attached to. Returns 0 if not attached.

&nbsp;

# FUNCTIONS

## GLOBAL

*   System_run(string filename, SCENE MainScene) - Runs the selected script under the current lua_State. Used for loading in function definitions and lua apis.

## SCENE

*   Scene:addSound(string filename, number x, number y, number z, number loop(1 or 0)) - adds and plays sound (filename)
*   Scene:getSound(number id) - returns sound (id)
*   Scene:SLog(string info) - prints (info) to the log
*   Scene:SNLog(string info, number data) - prints &quot;info : data&quot; to log
*   Scene:SSLog(string info, string data) - prints &quot;info : data&quot; to log
*   Scene:setDebug(number level(0-3)) - sets the level of debug to (level)
*   Scene:addMesh(string filename, number x, number y, number z, &nbsp;number rotx, number roty, number rotz, number scalex, number scaley, number scalez) - Adds mesh (filename) to the scene at the set pos, rot, and scale. Returns mesh ID.
*   Scene:getMesh(number id) - returns Mesh at (id)
*   Scene:addAnimatedMesh({SAME ARGUMENTS AS Scene:addMesh}) - Adds animated mesh (filename) to the scene set pos, rot, scale. Returns AnimatedMesh ID.
*   Scene:getAnimatedMesh(number id) - returns AnimatedMesh at (id)
*   Scene:addParticle(number x, number y, number z, number xdir, number ydir, number zdir, number xscale, number yscale, number zscale, string filename) - Adds a particle system at (x, y, z) facing (xdir, ydir, zdir), with scale (xscale, yscale, zscale), using (filename) as the particle sprite. Returns ParticleSystem ID.
*   Scene:addEmpty(number x, number y, number z, number xrot, number yrot, number zrot, number xscale, number yscale, number zscale) - Adds an empty object at set location, rotation, and scale. Returns emptyobject id.
*   Scene:getEmpty(number id) - returns EmptyObject at (id)
*   Scene:addCamera(number type(0-2)) - Adds a camera to the scene. TYPES: 1 = FPS camera, 2 = FREE camera, 3 = MAYA STYLE Focus camera
*   Scene:getCamera() - Returns the active camera
*   Scene:getKey(number EKEY_CODE) - Returns whether the key is depressed or not. For a list of key codes, look at the Irrlicht 1.8 documentation.
*   Scene:createCharacter(number height, number width, number stairheight) - Creates a character physics controller of (height, width) and can climb stairs of height (stairheight) <span style="color:#FF0000;">[WARNING! EXPERIMENTAL! TO BE PATCHED SOON!]</span>
*   Scene:modifyCharacter(string function, ...data...) - Modifies character data. Check table below for character funcitons.
*   Scene:getCharacterData(string function) - returns character data at (function). Check table below for character datapoints
*   Scene:moveCharacter(number x, number y, number z, number camdirx, number camdiry, &nbsp;number camdirz, number speed) - Moves player in respect to the camera with multiplier (speed).
*   Scene:setPhysicsDebug(number debug(0-1)) - Sets physics debug mode. 0 for none, 1 for full.
*   Scene:setSkydome(string filename) - Sets the skydome image.
*   Scene:removeObject(number id) - removes object (id)
*   Scene:setTimeScale(number timescale (defaults to 0.004)) - sets the physics timescale. Useful for faster or slower physics.
*   Scene:getTimeScale() - returns the current physics timescale.
*   Scene:addButton(string title, string mouseover, number x1, number y1, number x2, number y2, number parentID, string scriptFilename) - Adds a button with text (title) and mouseover text of (mouseover) at (x1, y1, x2, y2). Runs the "onClick" function in the script at (scriptFilename). Returns the ID of the gui object.

## MESH

*   <div>Mesh:setPos(number x, number y, number z) - Sets position of Mesh.</div>
*   <div>Mesh:setRot(number x, number y, number z) - Sets rotation of Mesh.</div>
*   <div>Mesh:setScale(number x, number y, number z) - Sets scale of Mesh.</div>
*   <div>Mesh:addCollider(SCENE MainScene, string type (see types chart), number mass) - Creates a collider on Mesh of (type) and (mass)</div>
*   <div>Mesh:toObject() - Returns the OBJECT type of Mesh.</div>

## ANIMATEDMESH

ANIMATEDMESH contains all the functions of MESH, with these few added.

*   AnimatedMesh:setFrameLoop(number first, number last) - Sets the animation frame range of the current animation.
*   AnimatedMesh:setSpeed(number fps) - Sets the speed of the animation in Frames per Second.

## PARTICLE

*   Particle:setAge(number minAge, number maxAge) - Sets the minimum and maximum age of particles.
*   Particle:setColors(number r1, number g1, number b1, number a1, number r2, number g2, number b2, number a2) - Sets the color tint of the particles as they progress through their age.
*   Particle:setDirection(number x, number y, number z) - Sets the direciton in which the particles are emitted.
*   Particle:setPosition(number x, number y, number z) - Sets the position of the particle emitter.
*   Particle:setScale(number x, number y, number z) - Sets the scale of the particle emitter and particles.
*   Particle:setRate(number minRate, number maxRate) - Sets the minimum and maximum rate of particle emissions.
*   Particle:setSize(number minSize, &nbsp;number maxSize) - Sets the minimum and maximum size of particles.
*   Particle:addAffector(string affector (see affectors table)) - Adds an affector to the current particle system.
*   Particle:addCollider(SCENE MainScene, string type (see OBJECT collider types table), number mass) - Adds a collider to the particle system
*   Particle:toObject() - Returns OBJECT type of Particle.

## SOUND

*   Sound:load(string filename, number x, number y, number z, number loop(0-1)) - Loads sound (filename) and plays it at (x, y, z). If loop = 1, it will loop the track.
*   Sound:stop() - Stops Sound.
*   Sound:isPlaying() - Returns 1 if Sound is playing. Returns 0 otherwise.
*   Sound:setVolume(number volume) - Sets the volume of Sound.
*   Sound:setPosition(number x, number y, number z) - Sets the position of the sound.
*   Sound:setDropoff(number minDistance, number maxDistance) - Sets the dropoff of the sound.
*   Sound:enableChorus(number wetDryMix, number depth, number feedback, number frequency) - Enables chorus effect on Sound
*   Sound:disableChorus() - Disables the chorus effect on Sound.
*   Sound:enableCompressor(number gain, number attack, number release) - Enables a compressor effect on Sound
*   Sound:disableCompressor() - Disables compressor effect on Sound.
*   Sound:enableDistortion(number gain, number edge, number PostEQCenterFreq, number PostEQBandwidth, number preLowPassCutoff) - Enables Distortion effect on Sound.
*   Sound:disableDistortion() - Disables distortion effect.
*   Sound:enableEcho(number wetDryMix, number feedback, number leftDelay, number rightDelay, number PanDelay) - Enables Echo effect on Sound.
*   Sound:disableEcho() - Disables Echo Effect on Sound
*   Sound:enableReverb(number gain, number reverbMix, number reverbTime, number highFreqRTRatio) - Enables Reverb effect on Sound.
*   Sound:disableReverb() - Disables Reverb effect on Sound.

## CAMERA

*   Camera:setFOV(number fov) - Sets the Field of View of the camera.
*   Camera:getFOV() - Returns the Field of View of the camera
*   Camera:setClipping(number nearClipping, number farClipping) - Sets the near and far clipping distances.
*   Camera:getClipping() - Returns (nearClipping, farClipping).
*   Camera:setTarget(OBJECT target) - Sets camera target to (target)
*   Camera:setAspect(number ratio) - Sets the camera aspect ratio.
*   Camera:setOffset(number x, number y, number z) - Adds an offset value to the camera&#39;s position. Useful for FPS camera.
*   Camera:setPosition(number x, number y, number z) - Sets the camera position.

## EMPTYOBJECT

*   EmtpyObject:setPosition(number x, number y, number z) - Sets the position of the EmptyObject.
*   EmptyObject:setRotation(number x, number y, number z) - Sets the rotation of the EmptyObject.
*   EmptyObject:setScale(number x, number y, number z) - Sets the scale of the EmptyObject.
*   EmptyObject:addCollider(SCENE MainScene, string type(see Object Collider Types table), number mass) - Adds a collider to the EmptyObject of (type) and (mass)
*   EmptyObject:toObject() - Returns OBJECT type of EmptyObject.

## OBJECT

*   Object:getCollider() - Returns attached collider.
*   Object:getPosition() - Returns (x, y, z) position.
*   Object:getRotation() - Returns (x, y, z) rotation.
*   Object:getScale() - Returns (x, y, z) scale.
*   Object:setPosition(number x, number y, number z) - Sets position of Object.
*   Object:setRotation(number x, number y, number z) - Sets rotation of Object.
*   Object:setScale(number x, number y, number z) - Sets scale of Object.
*   Object:getName() - Returns name of object.
*   Object:setName(string name) - Sets the name of Object.
*   Object:getID() - Returns the ID of Object,
*   Object:addScript(SCENE MainScene, string filename) - Attaches a script to an object. The script MUST contain a function &quot;init&quot; a funciton &quot;update&quot; and a function &quot;render&quot;. If it lacks any of these, the program will fail to run.
*   Object:setMaterial(string materialType(see Material Types table)) - Sets the material type of Object.
*   Object:setMaterialFlag(string flag(see Material Flags table), ...values...) - Sets the values of (flag).
*   Object;setMaterialTexture(SCENE MainScene, number texture, string filename) &nbsp;- Sets (texture) to (filename).
*   Object:attachTo(OBJECT o) - Attaches Object to (o).

## COLLIDER

*   Collider:setVelocity(number x, number y, number z) - Sets velocity of Collider.
*   Collider:setFriction(number friciton) - Sets the friction of Collider
*   Collider:setDamping(lDamping, aDamping) - Sets the linear and angular damping of Collider.
*   Collider:setMass(number mass) - Sets the mass of Collider.
*   Collider:checkCollisionWith(OBJECT o) - DEPRICATED/IN PROGRESS. CURRENTLY NOT WORKING.

# <span style="color:#FF0000;">TABLES</span>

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