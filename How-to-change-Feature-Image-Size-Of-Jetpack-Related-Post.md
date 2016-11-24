To change size of Feature image thumbnail you can do step by step:
1. Go to jetpack\modules\related-posts\jetpack-related-posts.php
2. Find "jp-relatedposts-post-img"
3. Replace code
<img class="jp-relatedposts-post-img" src="http://jetpackme.files.wordpress.com/2014/08/1-wpios-ipad-3-1-viewsite.png?w=350&amp;h=200&amp;crop=1" width="350" alt="Big iPhone/iPad Update Now Available" scale="0">
To: get_the_post_thumbnail( $post_id, 'full' );
Demo: https://myfrogtee.com/2016-t-shirt-trends/member-berries/ugly-sweater/