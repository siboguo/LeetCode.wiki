Successor = "after node", i.e. the next node in the inorder traversal, or the smallest node after the current one.

Predecessor = "before node", i.e. the previous node in the inorder traversal, or the largest node before the current one.

There are two possible situations here :

Node has a right child, and hence its successor is somewhere lower in the tree. To find the successor, go to the right once and then as many times to the left as you could.
pic

Node has no right child, then its successor is somewhere upper in the tree. To find the successor, go up till the node that is left child of its parent. The answer is the parent. Beware that there could be no successor (= null successor) in such a situation.
pac

fic