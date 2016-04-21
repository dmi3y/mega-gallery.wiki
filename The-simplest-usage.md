1. Drop jQuery and `build/index.js` script to the page all together with `build/index.css`.
2. Follow the markup sample (as v2.0.0). Note: it is subject to change for the future versions:
    ````html
		<div class="mg-body">
			<span data-navigation="right" class="mg-navigate-right"></span>
			<span data-navigation="left" class="mg-navigate-left"></span>
			<ul class="mg-inner">
				<li class="mg-item">
				    <div class="mg-item-teaser">
				        <h3 class="mg-item-header">Title goes here.</h3>
				        <div class="mg-item-text">Some Text...</div>
				    </div>
				    <div class="mg-item-image">
				        <img src="gallery/image1.jpg" alt="This is sample entry">
				    </div>
				</li>
				<!-- ...... repeat `li` 5 times for the best results ...... -->
			</ul>
		</div>

    ````
3. Make sure you have at least 5 gallery items to provide best user experience.
4. Initiate gallery script with following snippet.

    ````js
        $('.mg-body').mgGallery()
    ````

[Example](http://codepen.io/dmi3y/full/mPBZoL/) on Codepen.
