## Functions

<dl>
<dt><a href="#printInfo">printInfo()</a></dt>
<dd><p>Prints a styled message to console saying rorke version and author</p>
</dd>
<dt><a href="#createApp">createApp()</a> ⇒ <code>Object</code></dt>
<dd><p>Creates a pixi app and appends it to the canvas</p>
</dd>
<dt><a href="#start">start()</a></dt>
<dd><p>Starts the game - Runs the load function</p>
</dd>
<dt><a href="#runLoad">runLoad()</a></dt>
<dd><p>Loads all textures and spritesheets</p>
</dd>
<dt><a href="#runCreate">runCreate()</a></dt>
<dd><p>Runs once, create sprites etc.</p>
</dd>
<dt><a href="#runUpdate">runUpdate()</a></dt>
<dd><p>Runs every frame - Updates all game objects</p>
</dd>
<dt><a href="#handleCamera">handleCamera()</a></dt>
<dd><p>Assigns the cameraMoveBools - Whether or not the camera requires movement(left, right, up and down)</p>
</dd>
<dt><a href="#updateSprites">updateSprites(dt)</a></dt>
<dd><p>Update pixi sprite values according to rorke sprite values</p>
</dd>
<dt><a href="#updateGroups">updateGroups(dt)</a></dt>
<dd><p>Update pixi sprite values according to rorke sprite values for each sprite in group</p>
</dd>
<dt><a href="#updateTexts">updateTexts()</a></dt>
<dd><p>Update pixi text values according to rorke text values</p>
</dd>
</dl>

<a name="printInfo"></a>

## printInfo()
Prints a styled message to console saying rorke version and author

**Kind**: global function  
<a name="createApp"></a>

## createApp() ⇒ <code>Object</code>
Creates a pixi app and appends it to the canvas

**Kind**: global function  
**Returns**: <code>Object</code> - A pixi app  
<a name="start"></a>

## start()
Starts the game - Runs the load function

**Kind**: global function  
<a name="runLoad"></a>

## runLoad()
Loads all textures and spritesheets

**Kind**: global function  
<a name="runCreate"></a>

## runCreate()
Runs once, create sprites etc.

**Kind**: global function  
<a name="runUpdate"></a>

## runUpdate()
Runs every frame - Updates all game objects

**Kind**: global function  
<a name="handleCamera"></a>

## handleCamera()
Assigns the cameraMoveBools - Whether or not the camera requires movement(left, right, up and down)

**Kind**: global function  
<a name="updateSprites"></a>

## updateSprites(dt)
Update pixi sprite values according to rorke sprite values

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| dt | <code>Number</code> | delta time - Time since last update |

<a name="updateGroups"></a>

## updateGroups(dt)
Update pixi sprite values according to rorke sprite values for each sprite in group

**Kind**: global function  

| Param | Type | Description |
| --- | --- | --- |
| dt | <code>Number</code> | delta time - Time since last update |

<a name="updateTexts"></a>

## updateTexts()
Update pixi text values according to rorke text values

**Kind**: global function  
