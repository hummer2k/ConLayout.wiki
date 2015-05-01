Currently there are 5 layout instructions:

1. `layout`
2. `blocks`
3. `remove_blocks`
4. `view_helpers`
5. `include`

## 1. `layout`

sets the layout template:

````php
<?php 
return [
    'layout' => 'layout/2cols-left'
];
````

## 2. `blocks`

add blocks to layout:

````php
<?php
return [
    'blocks' => [
        /**
         * unique block id
         * can be referenced within the layout model by 
         * ConLayout\Layout\Layout::getBlock('my.unique.block.id');
         */
        'my.unique.block.id' => [
            /**
             * Can extend from ConLayout\Block\AbstractBlock
             * Should implement ConLayout\Block\BlockInterface
             * optional, defaults to Zend\View\ViewModel
             */
            'class' => 'Application\Block\SomeWidget',
            /**
             * template only optional when already declared in block class
             */
            'template' => 'path/to/template',
            /**
             * where should this block be displayed?
             * syntax: <block-id>::<capture_to>
             * if no "::"-delimiter found it will be added as a child of root
             * in this case the block will be added as a child of the block with 
             * id 'footer' and captured to the 'content' variable in the template
             */
            'capture_to' => 'footer::content',
            /**
             * set variables for this block that can be access as $this->var1, 
             * $this->var2 in the template
             */
            'variables' => [
                'var1' => 'Hello',
                'var2' => 'World'
            ],
            /**
             * add options, for example to define the sort order
             */
            'options' => [
                'order' => -10
            ],
            /**
             * perform some actions on the block class/method calls
             */
            'actions'   => [
                'method' => ['param1', 'param2', 'param3'] // $block->method('param1', 'param2', 'param3');
            ]            
        ]
    ]
];
````