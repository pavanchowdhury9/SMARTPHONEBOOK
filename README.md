# SMARTPHONEBOOK
A contact management system developed using C programming and the Trie data structure. It supports adding, editing, deleting, and searching contacts by name or phone number, with real-time suggestions, favourites, alphabetical sorting, and file handling for permanent data storage.
typedef struct Node {
    struct Node *child[128];  // one slot per ASCII character
    Contact *data;            // set only where a key ends
} Node;
1. insert()
c
void insert(Node *root, const char *key, Contact *c) {

It takes the top of the trie, the name (key) and that contact's details (c).

c
for (; *key; key++) {

Goes through the name one letter at a time, stopping at \0.

c
int i = tolower((unsigned char)*key) & 127;

Converts the letter to lowercase and then to an index from 0 to 127. For example, 'A' becomes 'a', which is 97.

c
if (!root->child[i]) root->child[i] = newNode();

If there is no node for this letter, it creates one.

c
root = root->child[i];

Moves down to that letter's node.

c
root->data = c;

After the last letter, it attaches the contact there.

2. collect()
c
if (!n || *cnt >= max) return;

Stops if there is no node or the list is full.

c
if (n->data) out[(*cnt)++] = n->data;

If a name ends here, it adds that contact to the results and increases the count.

c
for (int i = 0; i < 128; i++)
    collect(n->child[i], out, cnt, max);

Calls itself on every child. This is recursion.

Example

You insert "Anil" and "Ananya", which share a → n. When you type "an", the program first walks to the n node (that step is in your search code, not on this slide). Then collect() starts there and finds both names.

One thing to check: collect() alone would find Ananya before Anil, because 'a' comes before 'i'. Your slide 9 screenshot shows Anil first, so your code may re-order results, perhaps by recent calls. Find that part before a judge asks.
