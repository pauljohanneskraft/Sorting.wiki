BinaryTreeSort is a sorting algorithm.


# How it works

## Performance

## Variants
### AVL

AVL trees automatically rearrange to assure that a tree stays balanced.

### Composite

The composite-pattern is used in trees to assure that the left or right leaf is not null/nil (depending on programming language), but has a leaf implemented with methods, where is implemented what to do, when/if the leaf would have been inexistent. 

This can be done by declaring a abstract superclass or interface from which a node- and a leaf-class derive.
All the methods that could happen to be called by a leaf-object should be declared in the superclass/interface.
The node-class can be implemented just like the non-composite-variant but all the if-clauses. 
The leaf-class can be implemented with all the statements of the if-clauses.

# Implementations

## Swift

## Java