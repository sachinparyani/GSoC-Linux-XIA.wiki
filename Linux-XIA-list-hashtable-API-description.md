#Linux XIA list hashtable API description#

Before checking the description, it is important to know the data structures involved. Here are the data structures involved with the Linux XIA list hash table:

`struct list_fib_xid {`

              /* Pointers to add this struct in bucket lists of an XID table. */

              struct hlist_node fx_branch_list[2];

`};`

`struct fib_xid_buckets {`

              /* Heads of bucket lists. */

              struct hlist_head *buckets;

              /* Number of buckets; it is a power of 2. */

              int divisor;

`};`

`struct list_fib_xid_table {`

             /* Buckets. */

             struct fib_xid_buckets __rcu *fxt_active_branch;

             struct fib_xid_buckets fxt_branch[2];

             struct xia_lock_table *fxt_locktbl;



             /* Used to minimize collisions on the lock table. */

             u32 fxt_seed;



             struct work_struct fxt_rehash_work;

             /* Avoid writers while rehashing table. */

             rwlock_t fxt_writers_lock;

`};`

[Link to the google doc that contains the description of the Linux XIA list hash table APIs](https://docs.google.com/document/d/1vE5cRj8Yx3p8y7nBvVYiRRY-QQkwNv0MSAViF2UmALo/edit?usp=sharing)