## Pengertian Traversal

Proses traversal adalah proses melakukan kunjungan pada setiap node pada suatu binary tree tepat satu kali. Dengan melakukan kunjungan secara lengkap, maka akan didapatkan urutan informasi secara linier yang tersimpan dalam sebuah binary tree.

## Traversal Binary Search Tree

Terdapat 3 cara melakukan traversal pada Binary Search Tree, yaitu Preorder, Inorder, dan postorder.

### Preorder Traversal

![Preorder traversal](img/m2-Preorder-Traversal.png)

>Sumber gambar : https://www.techiedelight.com/wp-content/uploads/Preorder-Traversal.png

#### Primary Function
```cpp
void traversePreorder() {
    __preorder(_root);
}
```

#### Utility Function
```cpp
void __preorder(BSTNode *root) {
    if (root) {
        printf("%d ", root->key);
        __preorder(root->left);
        __preorder(root->right);
    }
}
```

### Inorder Traversal

![Inorder traversal](img/m2-Inorder-Traversal.png)

>Sumber gambar : https://www.techiedelight.com/wp-content/uploads/Inorder-Traversal.png

#### Primary Function
```cpp
void traverseInorder() {
    __inorder(_root);
}
```

#### Utility Function
```cpp
void __inorder(BSTNode *root) {
    if (root) {
        __inorder(root->left);
        printf("%d ", root->key);
        __inorder(root->right);
    }
}
```

### Postorder Traversal

![Postorder traversal](img/m2-Postorder-Traversal.png)

>Sumber gambar : https://www.techiedelight.com/wp-content/uploads/Postorder-Traversal.png

#### Primary Function
```cpp
void traversePostorder() {
    __postorder(_root);
}
```

#### Utility Function
```cpp
void __postorder(BSTNode *root) {
    if (root) {
        __postorder(root->left);
        __postorder(root->right);
        printf("%d ", root->key);
    }
}
```

## Referensi
- http://yuliana.lecturer.pens.ac.id/Struktur%20Data/PRAKTIKUM%202015/Praktikum%2026%20-%20Traversal%20BinaryTree.pdf
- https://www.techiedelight.com/inorder-tree-traversal-iterative-recursive/