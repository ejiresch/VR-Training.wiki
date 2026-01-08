<html>
<body>
<!--StartFragment-->

<h1 id="productfunctions" class="atx">Productfunctions</h1>

<h2 id="current-functions" class="atx">Current Functions</h2>
<p>All (already implemented) Productfunctions.</p>

<table>
<thead>
<tr>
<th>Function</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>/LF0010/</td>
<td><b>Putting on Gloves</b><br/>Putting on disposable gloves before performing specific procedures</td>
</tr>
<tr>
<td>/LF0020/</td>
<td><b>Filling Syringe</b><br/>Filling the syringe with water or another liquid by interacting with it while it is touching or snapped to a container</td>
</tr>
<tr>
<td>/LF0030/</td>
<td><b>Emptying Syringe</b><br/>Emptying the syringe into a port on the patient, for example into the feeding tube (sonde)</td>
</tr>
<tr>
<td>/LF0040/</td>
<td><b>Crushing Medicine</b><br/>Crushing medicine using a mortar to create powder that can be mixed with water</td>
</tr>
<tr>
<td>/LF0050/</td>
<td><b>Opening and Closing the Feeding Tube</b><br/>Interacting with the feeding tube opens it to flush, insert medicine or food, and closes it to prevent backflow</td>
</tr>
<tr>
<td>/LF0060/</td>
<td><b>Snapping Syringe into Place</b><br/>Locking the syringe into the correct position or connector</td>
</tr>
<tr>
<td>/LF0070/</td>
<td><b>Changing Disposable Gloves</b><br/>Removing used gloves and putting on a new pair of disposable gloves</td>
</tr>
<tr>
<td>/LF0080/</td>
<td><b>Applying Therapy</b><br/>Applying therapy by injecting the syringe at the wrist</td>
</tr>
<tr>
<td>/LF0090/</td>
<td><b>Removing Syringe</b><br/>Detaching the syringe from the connector or port after use</td>
</tr>
</tbody>
</table>

<p>.</p>

<h2 id="new-functions" class="atx">New Functions</h2>
<p>All (not implemented) Productfunctions.</p>

<table>
<thead>
<tr>
<th>Function</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>/LF0010/</td>
<td><b>Intuitive Grip Simulation</b><br/>Primary interaction buttons are reassigned to the grab and index finger buttons to improve intuitive handling.</td>
</tr>
<tr>
<td>/LF0020/</td>
<td><b>Hand Tracking</b><br/>The system can be controlled using hand gestures instead of controllers, based on Oculus hand tracking.</td>
</tr>
<tr>
<td>/LF0030/</td>
<td><b>Two-Hand Interaction</b><br/>The control system is extended to allow the use of both hands for processes that require two-hand interaction.</td>
</tr>
<tr>
<td>/LF0110/</td>
<td><b>Highlight Interactive Objects</b><br/>Objects that are relevant for the current task are highlighted in the scene using visual cues.</td>
</tr>
<tr>
<td>/LF0120/</td>
<td><b>Extended Whiteboard Information</b><br/>Descriptions and instructions on the whiteboard are improved to clarify current tasks.</td>
</tr>
<tr>
<td>/LF0130/</td>
<td><b>Orientation Aid / Guide</b><br/>A guidance system shows the user which direction to look during the tutorial.</td>
</tr>
<tr>
<td>/LF0140/</td>
<td><b>Visual and Audio Feedback System</b><br/>A feedback system highlights completed tasks visually and acoustically.</td>
</tr>
<tr>
<td>/LF0210/</td>
<td><b>Display Menu Scene</b><br/>An additional main menu scene is displayed to allow the game to be started from a menu.</td>
</tr>
<tr>
<td>/LF0220/</td>
<td><b>Animated Patient Representation</b><br/>The patient model is enhanced with animations to avoid a static, mannequin-like appearance.</td>
</tr>
<tr>
<td>/LF0230/</td>
<td><b>Tracheal Cannula Replacement</b><br/>The user can perform a tracheal cannula change as an interactive medical procedure.</td>
</tr>
<tr>
<td>/LF0240/</td>
<td><b>Apply Therapy</b><br/>Therapy can be applied using a syringe that can be filled and emptied as required, including controlled injection into the patient.</td>
</tr>
</tbody>
</table>

<p>.</p>

<h1 id="productdata" class="atx">Productdata</h1>

<h2 id="old-productdata" class="atx">Old relevant Productdata</h2>
<p>All potentially relevant product data for the previously implemented functions.</p>

<table>
<thead>
<tr>
<th>Function</th>
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr><td>/LD0010/</td><td>Patient Model</td><td>Patient 3D model</td></tr>
<tr><td>/LD0020/</td><td>Hand Model</td><td>Hand 3D model</td></tr>
<tr><td>/LD0030/</td><td>Glove Model</td><td>Glove model</td></tr>
<tr><td>/LD0031/</td><td>Disposable Glove Box Model</td><td>Disposable glove box model</td></tr>
<tr><td>/LD0040/</td><td>Syringe Model</td><td>Syringe 3D model</td></tr>
<tr><td>/LD0050/</td><td>Mortar Model</td><td>Mortar model</td></tr>
<tr><td>/LD0051/</td><td>Pestle Model</td><td>Pestle model used for grinding</td></tr>
<tr><td>/LD0060/</td><td>Water and Medicine Glass Model</td><td>Glass for water and medicine</td></tr>
<tr><td>/LD0070/</td><td>Medicine Tablet Model</td><td>Medicine tablet model</td></tr>
<tr><td>/LD0150/</td><td>Whiteboard Model</td><td>Whiteboard model</td></tr>
</tbody>
</table>

<p>.</p>

<h2 id="new-productdata" class="atx">New relevant Productdata</h2>
<p>All potentially relevant product data for the new functions.</p>

<table>
<thead>
<tr>
<th>Function</th>
<th>Name</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr><td>/LD0310/</td><td>Hand Tracking Skeleton Model</td><td>Virtual hand skeleton used to track finger and hand movements without controllers</td></tr>
<tr><td>/LD0320/</td><td>Gesture Interaction Zone</td><td>Invisible interaction zones for detecting gestures</td></tr>
<tr><td>/LD0330/</td><td>Two-Hand Alignment Helper</td><td>Helper object for aligning items during two-handed interaction</td></tr>
<tr><td>/LD0340/</td><td>Interactive Highlight Shader</td><td>Visual shader used to highlight objects relevant to the current task</td></tr>
<tr><td>/LD0350/</td><td>Orientation Arrow UI</td><td>Arrow-based UI that guides the user’s viewing direction</td></tr>
<tr><td>/LD0360/</td><td>Audio Feedback Cue</td><td>Audio feedback for completed actions</td></tr>
<tr><td>/LD0370/</td><td>Visual Task Feedback Effect</td><td>Visual effects to confirm task completion</td></tr>
<tr><td>/LD0380/</td><td>Main Menu Scene Model</td><td>3D scene used for the main menu</td></tr>
<tr><td>/LD0390/</td><td>Animated Patient Rig</td><td>Extended patient rig including breathing animations</td></tr>
<tr><td>/LD0400/</td><td>Tracheal Cannula Exchange Set</td><td>Set for tracheal cannula replacement</td></tr>
</tbody>
</table>

<!--EndFragment-->
</body>
</html>
