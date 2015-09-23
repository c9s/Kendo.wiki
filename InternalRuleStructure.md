The call flow of accessing one resource:

1. Use actor identifier to get actor rules
2. Use operation identifier to filter rules
3. Use target resource identifier to filter rules
4. Compare rules defined with actor record id and resource record id constraint
5. Compare rules defined wtih actor record id constraint.

Use actor record id to filter rules (if any)

The structure of rules:

## Proposal #1:

    'user' => [
        'create' => [
            'books' => [
                [ 'actor_record_id' => 10, 'resource_record_id' => 10, 'allow' => true, ],
                [ 'actor_record_id' => 10, 'resource_record_id' => 10, 'allow' => false, ],
            ],
            0 => [  ], // rules without resource constraint
        ],
        'update => [
            'books' => [
                [ ... ],
                [ ... ],
                [ ... ],
            ],
            'products' =>  [
                [ ... ],
                [ ... ],
                [ ... ],
            ],
        ],
    ],

## Proposal #2:

    'books' => [
        'create' => [
            'user' => [
                [ 'actor_record_id' => 10, 'resource_record_id' => 10, 'allow' => true, ],
                [ 'actor_record_id' => 10, 'resource_record_id' => 10, 'allow' => false, ],
            ],
            0 => [  ], // rules without actor constraint
        ],
        'update => [
            'admin' =>  [

            ],
        ],
    ],

## Proposal #3.1 with 2 levels, merge operations into mask

    'user' => [
        'books' => [
            [ 'op_mask' => 07777, 'actor_record_id' => 10, 'allow' => true, ],  // create | update | view
            [ 'op_mask' => 1 + 2 + 4, 'actor_record_id' => 10, ],
        ],
    ],

## Proposal #3.2:

    'user' => [
        'books' => [
            [ 'op' => 'create', 'actor_record_id' => 10, 'allow' => true, ],  // create | update | view
            [ 'op' => 'create.details', 'actor_record_id' => 10, 'allow' => true, ],  // create | update | view
            [ 'op' => 'update', 'actor_record_id' => 10, ],
        ],
    ],

