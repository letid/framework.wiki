```php
<?php
$this->html(
    array(
    	'div'=>array(
    		'text'=>'Message goes here',
    		'attr'=>array(
    			'class'=>'current'
    		)
    	)
    )
);
```
```html
<div class="current">Message goes here</div>
```
```php
<?php
$this->html(
    array(
    	'div'=>array(
    		'text'=>array(
    			'a'=>array(
    				'text'=>array(
    					'span'=>'isSpan', 'em'=>'isEm'
    				),
    				'attr'=>array(
    					'href'=>'#'
    				)
    			)
    		),
    		'attr'=>array(
    			'class'=>'current'
    		)
    	)
    )
);
```
```html
<div class="current">
    <a href="#">
        <span>isSpan</span>
        <em>isEm</em>
    </a>
</div>
```
```php
<?php
$this->html(
    array(
    	'ol'=>array(
    		'text'=>array(
    			array(
    				'li'=>array(
    					'text'=>array(
    						'strong'=>'isStrong', 'em'=>'isEm'
    					),
    					'attr'=>array(
    						'class'=>'firstClass'
    					)
    				)
    			),
    			array(
    				'li'=>array(
    					'text'=>'Second',
    					'attr'=>array(
    						'class'=>'secondClass'
    					)
    				)
    			)
    		),
    		'attr'=>array(
    			'class'=>'currentClass'
    		)
    	)
    )
);
```
```html
<ol class="currentClass">
    <li class="firstClass">
        <strong>isStrong</strong>
        <em>isEm</em>
    </li>
    <li class="secondClass">Second</li>
</ol>
```