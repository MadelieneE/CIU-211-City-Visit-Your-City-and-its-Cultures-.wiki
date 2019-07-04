How to add a simple loading screen to your site 
Link: https://www.superhi.com/video/how-to-add-a-simple-loading-screen-to-your-site 



WordPress 101: WordPress for beginner developers
https://alecaddd.com/wordpress-101-wordpress-beginner-developers/










Buttons

Click_me 

CSS Neon Button Hover Effects - Pure CSS Glowing Button on Hover - Tutorial
Online Tutorials
From <https://www.youtube.com/watch?v=XzXBdN6-1Gc> 

 




Create Neon Button Effetc With CSS - Speed Code - UXUI

From <https://www.youtube.com/watch?v=U4QReVWKZOU> 


SVG Stroke Button
A PEN BY Hossam Hassan

From <https://codepen.io/HussamHassan1994/pen/gQPgGQ> 


His Code: 

<!DOCTYPE html>
<html>
<head>
	<title>Neon Effect Button</title>
	<link href="https://fonts.googleapis.com/css?family=Oswald" rel="stylesheet">
</head>
<body>
<a href="#">Button</a>
</body>
</html>


body {
			background: #00041b;
			margin: 0;
			padding: 0;
		}
		* {
			font-family: 'Oswald', sans-serif;
		}
		a {
			background: #000;
			color: #DDD;
			height: 50px;
			width: 200px;
			display: block;
			position: absolute;
			top: 50%;
			left: 50%;
			transform: translate(-50%,-50%);
			text-align: center;
			line-height: 50px;
			text-decoration: none;
			letter-spacing: 4px;
			text-transform: uppercase;
			font-size: 22px;
			border-radius: 25px;
			overflow: hidden;
			cursor: pointer;
			transition: all 1s ease;
		}
		a:before {
			content: '';
			background: #ED4C67;
			height: 50px;
			width: 50px;
			position: absolute;
			left: 0;
			top: 0;
			border-radius: 50%;
			filter: blur(10px);
			transform: scale(1);
			z-index: -1;
			opacity: 0;
			transition: all 1s ease;
		}
		a:after {
			content: '';
			background: #5352ed;
			height: 50px;
			width: 50px;
			position: absolute;
			right: 0;
			top: 0;
			border-radius: 50%;
			filter: blur(10px);
			transform: scale(1);
			z-index: -2;
			opacity: 0;
			transition: all 1s ease;
		}
		a:hover {
			color: #FFF;
			box-shadow: -5px 0 30px 0 #ED4C67, 10px 0 30px 0 #5352ed;
		}
		a:hover:before, a:hover:after {
			opacity: 1;
			transform: scale(5,1);
		}








My Code : 





body {
			background: #00041b;
			margin: 0;
			padding: 0;
		}
		a {
			background: #000;
			color: #DDD;
			height: 50px;
			width: 200px;
			display: block;
			position: absolute;
			top: 50%;
			left: 50%;
			transform: translate(-50%,-50%);
			text-align: center;
			line-height: 50px;
			text-decoration: none;
			letter-spacing: 4px;
			text-transform: uppercase;
			font-size: 22px;
			border-radius: 25px;
			overflow: hidden;
			cursor: pointer;
			transition: all 1s ease;
		}
		a:before {
			content: '';
			background: #ED4C67;
			height: 50px;
			width: 50px;
			position: absolute;
			left: 0;
			top: 0;
			border-radius: 50%;
			filter: blur(10px);
			transform: scale(1);
			z-index: -1;
			opacity: 0;
			transition: all 1s ease;
		}
		a:after {
			content: '';
			background: #5352ed;
			height: 50px;
			width: 50px;
			position: absolute;
			right: 0;
			top: 0;
			border-radius: 50%;
			filter: blur(10px);
			transform: scale(1);
			z-index: -2;
			opacity: 0;
			transition: all 1s ease;
		}
		a:hover {
			color: #FFF;
			box-shadow: -5px 0 30px 0 #ED4C67, 10px 0 30px 0 #5352ed;
		}
		a:hover:before, a:hover:after {
			opacity: 1;
			transform: scale(5,1);
		}

