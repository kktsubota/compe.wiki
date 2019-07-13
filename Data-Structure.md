```
class UnionFind(object):
    def __init__(self, n):
        self.parent = {i: i for i in range(n)}
        self.rank = {i: 0 for i in range(n)}
        self.size = {i: 1 for i in range(n)}
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])

        return self.parent[x]
    
    def union(self, x, y):
        x = self.find(x)
        y = self.find(y)

        if x == y:
            return
        
        if self.rank[x] < self.rank[y]:
            self.parent[x] = y

        else:
            self.parent[y] = x

            if self.rank[x] == self.rank[y]:
                self.rank[x] += 1

        self.size[x] += self.size[y]
        self.size[y] = self.size[x]


    def get_size(self, x):
        return self.size[self.find(x)]
```

```
class UnionFind {
private:
    int n;
    vector<int> root;
    vector<int> depth;
public:
    UnionFind(int n);
    void unite(int k, int l);
    int find(int k);
};

UnionFind::UnionFind(int n)
{
    this->n = n;
    for (int i = 0; i < n; i++) {
        this->root.push_back(i);
        this->depth.push_back(1);
    }
    return;
}
void UnionFind::unite(int k, int l) {
    int root_of_k = find(k);
    int root_of_l = find(l);

    if (root_of_k == root_of_l) {
        return;
    }
    if (depth[root_of_k] <= depth[root_of_l]) {
        root[root_of_k] = root_of_l;
        if (depth[root_of_k] == depth[root_of_l]) {
            depth[root_of_k]++;
        }
    } else {
        root[root_of_l] = root_of_k;
    }
    return;
}

int UnionFind::find(int k) {
    if (root[k] != k) {
        root[k] = find(root[k]);
    }
    return root[k];
}
```