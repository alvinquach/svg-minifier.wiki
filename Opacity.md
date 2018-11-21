## Gradients
The `opacity` property does have any effects on gradients. The gradient will be rendered as if it had 100% opacity. This issue occurs under the following conditions:
* When the `opacity` property is directly applied to the element using the gradient. The `stroke-opacity` and `fill-opacity` properties are also broken when applied to a gradient stroke or fill, respectively.

  Examples:
  ```
	<linearGradient id="b9" gradientUnits="userSpaceOnUse" x1="70250" y1="28602" x2="70887" y2="30980">
		<stop offset="0" stop-opacity="0"/>
		<stop offset=".3"/>
		<stop offset=".9"/>
		<stop offset="1" stop-opacity="0"/>
	</linearGradient>
	<path opacity=".4" fill="url(#b9)" d="M69978,28684c463,561,1047,1622,1181,2222C70868,30176,70472,29506,69978,28684z"/>
  ```
  ```
	<linearGradient id="a2" gradientUnits="userSpaceOnUse" x1="57432" y1="25436" x2="58949" y2="25843">
		<stop offset=".5" stop-color="#7DB3E6" stop-opacity="0"/>
		<stop offset=".9" stop-color="#7DB3E6"/>
	</linearGradient>
	<path fill="url(#a2)" fill-opacity=".5" d="M57116,26614h793c363-355,736-685,1096-982v-1038"/>
  ```

* When the element inherits the `opacity` from a parent group. Example:
  ```
	<g opacity=".6">
		<linearGradient id="a3" gradientUnits="userSpaceOnUse" x1="59170" y1="27148" x2="59411" y2="26829">
			<stop offset="0" stop-color="#C4FEFF" stop-opacity="0"/>
			<stop offset=".7" stop-color="#C4FEFF"/>
		</linearGradient>
		<path fill="url(#a3)" d="M59438,26849l-241,319l-55-42l241-319"/>
	</g>
  ```
Opacity levels directly applied to gradient stops will still work, and is currently the only way to get transparency in gradients.