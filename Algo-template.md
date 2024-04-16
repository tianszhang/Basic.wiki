C++常用便捷技巧
前言.1
基于平衡二叉树（红黑树）的存储方式，set, map, multiset, multimap，unordered_map, unorder_set 甚至vector等等容器他们都用一些共同的操作
size()
empty()
clear()
begin()/end()
lower_bound/upper_bound 
这两个二分查找操作可以在set，数组，vector，map中使用；
 
数组 或者 vector 中的语法：
序列是升序的（从小到大）
lower_bound(begin(),end(),x) //返回序列中第一个大于等于x的元素的地址
upper_bound(begin(),end(),x) //返回序列中第一个大于x的元素的地址
 
序列是降序的（从大到小）
lower_bound(begin(),end(),x,greater<tpye>()) //返回序列中第一个小于等于x的元素的地址
upper_bound(begin(),end(),x,greater<type>()) //返回序列中第一个小于x的元素的地址
 
 
set 或者 map 中的语法：
和数组差不多，只不过返回的是迭代器：
s.lower_bound(x) //返回序列中第一个大于等于x的元素的地址
s.upper_bound(x) //返回序列中第一个大于x的元素的地址
 
 
重点注意：如果当前序列中找不到符合条件的元素，那么返回end(),对于数组来说，返回查询区间的首地址位置，对于set来讲，返回end()-1后面元素的迭代器，也就是begin();
set 
set/multiset
前者去重后者不去重
 
intsert() 插入一个数
 
find() 查找一个数
 
count() 返回一个数的个数
 
erase()
   (1) 输入是一个数x，删除所有x   O(k + logn)
   (2) 输入一个迭代器，删除这个迭代器
map
map/multimap 
(它们都是关联容器，增删效率为log级别，并且依据key能自动排序，默认小于，前者key不允许重复，后者允许)
    insert()  插入的数是一个pair
    erase()  输入的参数是pair或者迭代器
    find()
    []  注意multimap不支持此操作。 时间复杂度是 O(logn)
    lower_bound()/upper_bound()
bitset 
bitset常用构造函数有四种，如下
    bitset<4> bitset1;　　//无参构造，长度为４，默认每一位为０
 
    bitset<8> bitset2(12);　　//长度为８，二进制保存，前面用０补充
 
    string s = "100101";
    bitset<10> bitset3(s);　　//长度为10，前面用０补充
    
    char s2[] = "10101";
    bitset<13> bitset4(s2);　　//长度为13，前面用０补充
 
    cout << bitset1 << endl;　　//0000
    cout << bitset2 << endl;　　//00001100
    cout << bitset3 << endl;　　//0000100101
    cout << bitset4 << endl;　　//0000000010101
    
bitset, 圧位（存放一个十进制数的二进制，可以像数组一样来使用）
    bitset<10000> s;
    ~, &, |, ^
    >>, <<
    ==, !=
    []
 
    count()  返回有多少个1
 
    any()  判断是否至少有一个1
    none()  判断是否全为0
 
    set()  把所有位置成1
    set(k, v)  将第k位变成v
    reset()  把所有位变成0
    flip()  等价于~
    flip(k) 把第k位取反
二进制转bitset转string
uint32_t t=0xF80AB021;
bitset<32> bit2(t);
cout<<bit2<<endl;
string s=bit2.to_string();
reverse(s,5,5);
cout<<s<<endl;
string
字符串大小写转换
全转小写：ch|=32
全转大写：ch&=-33 (原理是32的补码（原码取反+1）再-1)
大小写对换（大写变小写，小写变大）ch^=32
string  是一个很强大的字符串类
 
size()/length()  返回字符串的长度
 
reverse(s.begin(),s.end());    将字符串的反转
 
s.append(str)  在字符串后面加上字符串str
支持对两个字符串的 ’ + ‘ 操作，实现字符串的拼接（s.append(str)比 + 要慢）
 
s.erase(0,s.find_first_not_of('0'));  //利用string函数去除前导0
 
s1=s2.substr(起始下标，拷贝长度)    //string的截取
 
pos = s.find('x')  //返回string里面字符x的下标；
 
字符串转化为数字的库函数：
string str = "16";
int a = atoi(str.c_str());//能转换整数和小数，能报异常
int b = strtol(str.c_str(), nullptr, 10);//能指定进制
 
数字转化为字符串的函数：
int val=123456;
string s=to_string(val);
 
iterator erase(iterator p)：删除字符串中p所指的字符
iterator erase(iterator first, iterator last)：删除字符串中迭代器区间 [first, last) 上所有字符
string& erase(size_t pos, size_t len)：删除字符串中从索引位置 pos 开始的 len 个字符
__int128读写模板子
inline __int128 read(){
    __int128 x=0,f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-')
            f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9'){
        x=x*10+ch-'0';
        ch=getchar();
    }
    return x*f;
}
 
inline void print(__int128 x){
    if(x<0){
        putchar('-');
        x=-x;
    }
    if(x>9)
        print(x/10);
    putchar(x%10+'0');
}
排序和搜索
快速排序
//quick sort
/*
平均时间复杂度：O(NlogN)
最佳时间复杂度：O(NlogN)
最差时间复杂度：O(N^2)
空间复杂度：根据实现方式的不同而不同
① 从数列中挑出一个元素，称为 “基准”（pivot），
② 重新排序数列，所有元素比基准值小的摆放在基准前面，所有元素比基准值大的摆在基准的后面（相同的数可以到任一边）。在这个分区退出之后，该基准就处于数列的中间位置。这个称为分区（partition）操作。
③ 递归地（recursive）把小于基准值元素的子数列和大于基准值元素的子数列排序。
要注意pivot的选择要随机挑选.
 * */
template<typename T>
void QuickSort(std::vector<T> &nums, int l, int r) {
    if (r - l < 1) return;
    int first = l, last = r;
    int key = rand() % (r - l + 1) + l;
    swap(nums[key], nums[first]);
    T pivot = nums[first];
    while (first < last) {
        while (first < last && nums[last] >= pivot) last--;
        nums[first] = nums[last];
        while (first < last && nums[first] <= pivot) first++;
        nums[last] = nums[first];
    }
    nums[first] = pivot;//更新piv
    QuickSort(nums, l, first - 1);//递归排序 //以L为中间值，分左右两部分递归调⽤
    QuickSort(nums, first + 1, r);
}
归并排序
//merge sort
/*
 * 平均时间复杂度：O(nlogn)
最佳时间复杂度：O(n)
最差时间复杂度：O(nlogn)
空间复杂度：O(n)
排序方式：In-place
稳定性：稳定
不管元素在什么情况下都要做这些步骤，所以花销的时间是不变的，所以该算法的最优时间复杂度和最差时间复杂度及平均时间复杂度都是一样的为：O( nlogn )
归并的空间复杂度就是那个临时的数组和递归时压入栈的数据占用的空间：n + logn；所以空间复杂度为: O(n)。
归并排序算法中，归并最后到底都是相邻元素之间的比较交换，并不会发生相同元素的相对位置发生变化，故是稳定性算法。
 */
void merge_sort(vector<int> &nums, vector<int> &temp, int l, int r) {
    if (l >= r) return;
    int mid = (l + r) / 2;
    int start1 = l, end1 = mid, start2 = mid + 1, end2 = r;
    merge_sort(nums, temp, start1, end1);
    merge_sort(nums, temp, start2, end2);
    int k = l;
    while (start1 <= end1 && start2 <= end2) temp[k++] = nums[start1] < nums[start2] ? nums[start1++] : nums[start2++];
    while (start1 <= end1) temp[k++] = nums[start1++];
    while (start2 <= end2) temp[k++] = nums[start2++];
    for (k = l; k <= r; k++) nums[k] = temp[k];
}
堆排序
//heap sort
/*
 * 平均时间复杂度：O(nlogn)
最佳时间复杂度：O(nlogn)
最差时间复杂度：O(nlogn)
稳定性：不稳定
堆排序其实也是一种选择排序，是一种树形选择排序。
只不过直接选择排序中，为了从R[1…n]中选择最大记录，需比较n-1次，然后从R[1…n-2]中选择最大记录需比较n-2次。
事实上这n-2次比较中有很多已经在前面的n-1次比较中已经做过，而树形选择排序恰好利用树形的特点保存了部分前面的比较结果，因此可以减少比较次数。
对于n个关键字序列，最坏情况下每个节点需比较log2(n)次，因此其最坏情况下时间复杂度为nlogn。堆排序为不稳定排序，不适合记录较少的排序。
 * */
void max_heapify(vector<int> &nums, int start, int end) {
    int dad = start;
    int son = 2 * dad + 1;
    while (son <= end) {
        if (son+1<=end&&nums[son] < nums[son + 1]) son++;
        if (nums[dad] > nums[son]) return;
        else {
            //如果不做子节点和孙节点比较并下沉遍历的操作,无法保证较大的值一定上浮
            swap(nums[dad], nums[son]);
            dad = son;
            son = 2 * dad + 1;
        }
    }
}

void heap_sort(vector<int> &nums) {
    //初始化，i从最后一个父节点开始调整. 注意计数是从0开始的,这个一定能找到最后一个父节点
    //这一轮循环的目的是让最大的数一定能上浮到根节点
    for (int i = nums.size() / 2 - 1; i >= 0; i--) max_heapify(nums, i, nums.size() - 1);
    for (int i = nums.size() - 1; i > 0; i--) {
        swap(nums[0], nums[i]);
        max_heapify(nums, 0, i - 1);
    }
}

二分查找
宫水三叶的模板，不管是找到target/找不到target/找第一次/最后一次出现的位置，最后l和r都是出现在同一位置，这样结束循环
其中「二分」模板其实有两套，主要是根据 check(mid) 函数为 true 时，需要调整的是 l
指针还是 r 指针来判断。

当 check(mid) == true 调整的是 l 时：计算 mid 的方式应该为
long l = 0, r = 1000009;
while (l < r) {
    long mid = l + r + 1 >> 1;
    if (check(mid)) { //这里的check函数就是代表包含符合条件的情况
        l = mid;
    } else {
        r = mid - 1;
    }
}
最后如果找到，是落在最后一个符合的位置的.

当 check(mid) == true 调整的是 r 时：计算 mid 的方式应该为
long l = 0, r = 1000009;
while (l < r) {
    long mid = l + r >> 1;
    if (check(mid)) {
        r = mid;
    } else {
        l = mid + 1;
    }
}
最后如果找到，是落在第一个符合的位置的.

寻找第一个和最后一个出现位置
第一个（找第一个的意思就是要往左滑，往左滑就是要right往左调整，check条件为true需要调整right时，那mid=l+r>>1)
    int l = 0, r = n - 1;
    while (l < r) {
      int mid = l + r >> 1;
      if (nums[mid] >= target) {
        r = mid;
      } else {
        l = mid + 1;
      }
    }
最后一个（找最后一个意思就是往右滑，往右滑那就是left需要往右调整，check条件为true需要调整left时，那mid=l + r + 1 >> 1）
      l = 0;
      r = n - 1;
      while (l < r) {
        int mid = l + r + 1 >> 1;
        if (nums[mid] <= target) {
          l = mid;
        } else {
          r = mid - 1;
        }
      }

浮点数二分模板
const double eps=1e-6;    // eps 表示精度，取决于题目对精度的要求
bool check(double x) {/* ... */} // 检查x是否满足某种性质
 
double bsearch_3(double l,double r)
{
    while (r-l>eps)
    {
        double mid = (l + r) / 2;//注意double类型不能用右移运算
        if (check(mid))  r = mid;
        else l = mid;
    }
    return l;
}
整数三分模板
三分整数求极值的时候，往往不在 最后l  或者 r的地方取，而是遍历l~r之后取极值
//以凸函数位例子 
int check(x){.....}     //返回判断当前点对应的函数值 
int bsearch_1(int l, int r)
{
    while (l < r-1)
    {
        //三分的两个中点有两种写法
        // m1 = l+(r-l)/3;
        // m2 = r-(r-l)/3;
        m1 = l+r>>1;
        m2 = m1+r>>1;
        if(check(m1) > check(m2)) r=m2;
        else l=m1;
    }
    return l;
}
//对于极大值的求法我觉得有个技巧吧，就是while里面的范围，l和 r 差的 范围可以扩大一点点 
//这样最后求极大值时可以遍历l到r，避免的精度不到位出现问题； 
浮点数三分模板
//以凸函数位例子 
double check(x){.....}     //返回判断当前点对应的函数值 
double bsearch_1(double l, double r)
{
    while (r-l>eps)
    {
        //三分的两个中点有两种写法
        // m1 = l+(r-l)/3;
        // m2 = r-(r-l)/3;
        m1 = (l+r)/2;
        m2 = (m1+r)/2;
        if(check(m1) > check(m2)) r=m2;
        else l=m1;
    }
    return l;
}
数据结构
单链表
递归反转单链表的一部分
ListNode successor = null; // 后驱节点

// 反转以 head 为起点的 n 个节点，返回新的头结点
ListNode reverseN(ListNode head, int n) {
    if (n == 1) {
        // 记录第 n + 1 个节点
        successor = head.next;
        return head;
    }
    // 以 head.next 为起点，需要反转前 n - 1 个节点
    ListNode last = reverseN(head.next, n - 1);

    head.next.next = head;
    // 让反转之后的 head 节点和后面的节点连起来
    head.next = successor;
    return last;
}
ListNode reverseBetween(ListNode head, int m, int n) {
    // base case
    if (m == 1) {
        return reverseN(head, n);
    }
    // 前进到反转的起点触发 base case
    head.next = reverseBetween(head.next, m - 1, n - 1);
    return head;
}

k个一组翻转链表
/** 反转区间 [a, b) 的元素，注意是左闭右开 */
ListNode reverse(ListNode a, ListNode b) {
    ListNode pre, cur, nxt;
    pre = null; cur = a; nxt = a;
    // while 终止的条件改一下就行了
    while (cur != b) {
        nxt = cur.next;
        cur.next = pre;
        pre = cur;
        cur = nxt;
    }
    // 返回反转后的头结点
    return pre;
}
ListNode reverseKGroup(ListNode head, int k) {
    if (head == null) return null;
    // 区间 [a, b) 包含 k 个待反转元素
    ListNode a, b;
    a = b = head;
    for (int i = 0; i < k; i++) {
        // 不足 k 个，不需要反转，base case
        if (b == null) return head;
        b = b.next;
    }
    // 反转前 k 个元素
    ListNode newHead = reverse(a, b);
    // 递归反转后续链表并连接起来
    a.next = reverseKGroup(b, k);
    return newHead;
}

堆
优先级队列构造大顶堆用less(<),小顶堆用greater(>)
class Solution {
    unordered_map<string,int> hashmap;
public:
    static bool cmp(pair<string,int>& u,pair<string,int>& v){
        return u.second==v.second?u.first>v.first:u.second<v.second;
    }
    vector<string> topKFrequent(vector<string>& words, int k) {
        int n=words.size();
        for(auto& word:words) hashmap[word]++;
        priority_queue<pair<string,int>,vector<pair<string,int>>,decltype(&cmp)> q(cmp);
        for(auto& it:hashmap){
            q.push(it);
            //if(q.size()>k) q.pop();
        }
        vector<string> ans(k);
        for(int i=0;i<=k-1;i++){
            string temp=q.top().first;
            ans[i]=temp;
            q.pop();
        }
        return ans;
    }
};
单调栈
下一个比当前数大（小）的数
class Solution {
public:
    vector<int> dailyTemperatures(vector<int>& temperatures) {
        int n=temperatures.size();
        stack<int> stk;
        vector<int> res(n);
        for(int i=0;i<n;i++){
            while(!stk.empty()&&temperatures[stk.top()]<temperatures[i]){
                res[stk.top()]=i-stk.top();
                stk.pop();
            }
            stk.push(i);
        }
        return res;
    }
};

int[] nextGreaterElement(int[] nums) {
    int n = nums.length;
    // 存放答案的数组
    int[] res = new int[n];
    Stack<Integer> s = new Stack<>(); 
    // 倒着往栈里放
    for (int i = n - 1; i >= 0; i--) {
        // 判定个子高矮
        while (!s.isEmpty() && s.peek() <= nums[i]) {
            // 矮个起开，反正也被挡着了。。。
            s.pop();
        }
        // nums[i] 身后的更大元素
        res[i] = s.isEmpty() ? -1 : s.peek();
        s.push(nums[i]);
    }
    return res;
}

二叉树
void traverse(TreeNode root) {
    if (root == null) {
        return;
    }
    // 前序位置
    traverse(root.left);
    // 中序位置
    traverse(root.right);
    // 后序位置
}

公共祖先
class Solution {
    TreeNode* ans=NULL;
public:
    TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
        dfs(root,p,q);
        return ans;
    }

    bool dfs(TreeNode* root, TreeNode* p, TreeNode* q){
        if(root==nullptr) return false;
        bool lson=dfs(root->left,p,q);
        bool rson=dfs(root->right,p,q);
        if( (lson&&rson) || (root->val==p->val||root->val==q->val)&&(lson||rson)) ans=root;
        return (lson||rson||root->val==p->val||root->val==q->val);
    }

};
BST
class Solution {
    long long pre=LONG_MIN;
public:
    bool isValidBST(TreeNode* root) {
        if(root==nullptr) return true;
        if(!isValidBST(root->left)) return false;
        if(root->val<=pre) return false;
        pre=root->val;
        return isValidBST(root->right);
    }
};
Trie Tree
class Trie {
private:
    vector<Trie*> children;
    bool isEnd;
public:
    Trie(): children(26),isEnd(false){}

    Trie* searchprefix(string& word){
        Trie* node=this;
        for(auto &ch:word){
            ch=ch-'a';
            if(node->children[ch]==nullptr){
                return nullptr;
            }
            node=node->children[ch];
        }
        return node;
    }
    
    void insert(string word) {
        Trie* node=this;
        for(auto &ch: word){
            ch=ch-'a';
            if(node->children[ch]==nullptr){
                node->children[ch]=new Trie();
            }
            node=node->children[ch];
        }
        node->isEnd=true;
    }
    
    bool search(string word) {
        Trie* node=this->searchprefix(word);
        return node!=nullptr&&node->isEnd;
    }
    
    bool startsWith(string prefix) {
        return searchprefix(prefix)!=nullptr;
    }
};
基础常用
DFS
矩阵DFS
// 二叉树遍历框架
void traverse(TreeNode root) {
    traverse(root.left);
    traverse(root.right);
}

// 二维矩阵遍历框架
void dfs(int[][] grid, int i, int j, boolean[][] visited) {
    int m = grid.length, n = grid[0].length;
    if (i < 0 || j < 0 || i >= m || j >= n) {
        // 超出索引边界
        return;
    }
    if (visited[i][j]) {
        // 已遍历过 (i, j)
        return;
    }
    // 进入节点 (i, j)
    visited[i][j] = true;
    dfs(grid, i - 1, j, visited); // 上
    dfs(grid, i + 1, j, visited); // 下
    dfs(grid, i, j - 1, visited); // 左
    dfs(grid, i, j + 1, visited); // 右
}
图的DFS
class Solution {
    vector<vector<int>> edges;
    vector<bool> visited;
    bool ans=false;
public:
    void dfs(vector<vector<int>>& edges,int x,int target){
        if(x==target){
            ans=true;
            return;
        }
        visited[x]=true;
        for(auto& v:edges[x]){
            if(!visited[v]) dfs(edges,v,target);
        }
    }

    bool findWhetherExistsPath(int n, vector<vector<int>>& graph, int start, int target) {
        edges.resize(n);
        visited.assign(n,false);
        for(auto& edge:graph){
            int from=edge[0],to=edge[1];
            edges[from].emplace_back(to);
        }
        dfs(edges,start,target);
        return ans;
    }
};
回溯
for 选择 in 选择列表:
    # 做选择
    将该选择从选择列表移除
    路径.add(选择)
    backtrack(路径, 选择列表)
    # 撤销选择
    路径.remove(选择)
    将该选择再加入选择列表
记忆化搜索
> > > class Solution {
> > >     int ans=0;
> > >     vector<pair<int,int>> dirs={{-1,0},{1,0},{0,-1},{0,1}};
> > >     vector<vector<vector<int>>> memo;
> > > public:
> > >     int findPaths(int m, int n, int maxMove, int startRow, int startColumn) {
> > >         memo.assign(m,vector<vector<int>>(n,vector<int>(maxMove+1,-1)));
> > >         return dfs(m,n,maxMove,0,startRow,startColumn);
> > >     }

> > >     int dfs(int m, int n, int maxMove,int index, int row, int Column){
> > >         if(index>maxMove) return 0;
> > >         else{
> > >             int sum=0;
> > >             if(row>=m||row<0||Column>=n||Column<0) return 1;
> > >             if(memo[row][Column][index]!=-1) return memo[row][Column][index];
> > >             for(auto& dir:dirs){
> > >                 int new_row=row+dir.first,new_column=Column+dir.second;
> > >                 sum+=dfs(m,n,maxMove,index+1,new_row,new_column);
> > >                 sum%=(int)(1e9+7);
> > >             }
> > >             memo[row][Column][index]=sum;
> > >             return sum;
> > >         }
> > >     }
> > > };
***

BFS
二叉树的BFS
class Solution {
public:
    vector<vector<int>> levelOrder(TreeNode* root) {
        //使用队列
        queue<TreeNode*> que;
        ···
        //将头节点加入队列
        if(root!=nullptr) que.push(root);
        ···
        //循环条件为队列不为空
        while(!que.empty()){
            //size表示当前层有多少个node
            int size=que.size();
            ···
            //根据size知道当前层遍历多少个node
            for(int i=0;i<size;i++){
                //从队列的头部取出节点，队列是先进先出，想象从队尾进来，所以最早的排在队头
                TreeNode* node=que.front();
                //将节点移出队列
                que.pop();
                
                //根据不同的要求对node做操作
                ···
                
                //将node的左右节点（如果有）加入队列
                if(node->left) que.push(node->left);
                if(node->right) que.push(node->right);
            }
            
            //如果每一层遍历完之后需要有操作，在这里做
            ···
        }
        
        ···
        return ans;
    }
};
图的BFS
// 计算从起点 start 到终点 target 的最近距离
int BFS(Node start, Node target) {
    Queue<Node> q; // 核心数据结构
    Set<Node> visited; // 避免走回头路
    
    q.offer(start); // 将起点加入队列
    visited.add(start);
    int step = 0; // 记录扩散的步数

    while (q not empty) {
        int sz = q.size();
        /* 将当前队列中的所有节点向四周扩散 */
        for (int i = 0; i < sz; i++) {
            Node cur = q.poll();
            /* 划重点：这里判断是否到达终点 */
            if (cur is target)
                return step;
            /* 将 cur 的相邻节点加入队列 */
            for (Node x : cur.adj()) {
                if (x not in visited) {
                    q.offer(x);
                    visited.add(x);
                }
            }
        }
        /* 划重点：更新步数在这里 */ 最短路徑
        step++;
    }
}

class Solution {
    vector<bool> color;
    vector<bool> visited;
    bool valid=true;
public:
    bool isBipartite(vector<vector<int>>& graph) {
        color.resize(graph.size());
        visited.assign(graph.size(),0);
        for(int i=0;i<graph.size();i++){
            if(!visited[i]){
                visited[i]=true;
                queue<int> q;
                q.push(i);
                while(!q.empty()){
                    int u=q.front();
                    q.pop();
                    for(int v:graph[u]){
                        if(!visited[v]){
                            color[v]=!color[u];
                            visited[v]=true;
                            q.push(v);
                        }
                        else{
                            if(color[u]==color[v]){
                                valid=false;
                                return valid;
                            }
                        }
                    }
                }
            }
        }
        return valid;
    }
};
矩阵/迷宫的BFS
class Solution {
public:
    bool hasPath(vector<vector<int>>& maze, vector<int>& start, vector<int>& destination) {
        vector<vector<bool>> visited(maze.size(),vector<bool>(maze[0].size(),false));
        vector<pair<int,int>> dirs={{-1,0},{1,0},{0,-1},{0,1}};
        queue<vector<int>> q;
        q.push(start);
        visited[start[0]][start[1]]=true;
        while(!q.empty()){
            int size=q.size();
            while(size){
                auto cur=q.front();
                q.pop();
                size--;
                for(auto& dir:dirs){
                    int new_i=cur[0],new_j=cur[1];
                    while(new_i>=0&&new_i<maze.size()&&new_j>=0&&new_j<maze[0].size()&&maze[new_i][new_j]==0){
                        new_i+=dir.first;
                        new_j+=dir.second;
                    }
                    if(!visited[new_i-dir.first][new_j-dir.second]){
                        if(new_i-dir.first==destination[0]&&new_j-dir.second==destination[1]) return true;
                        q.push({new_i-dir.first,new_j-dir.second});
                        visited[new_i-dir.first][new_j-dir.second]=true;
                    }
                }
            }
        }
        return false;
    }
};
字符串的BFS
class Solution {
    vector<char> keys={'A','C','T','G'};
public:
    int minMutation(string start, string end, vector<string>& bank) {
        unordered_set<string> cnt;
        unordered_set<string> visited;
        for(auto& w:bank) cnt.emplace(w);
        if(!cnt.count(end)) return -1;
        if(start==end) return 0;
        queue<string> q;
        q.emplace(start);
        visited.emplace(start);
        int step=1;
        while(!q.empty()){
            int size=q.size();
            for(int i=0;i<size;i++){
                string cur=q.front();
                q.pop();
                for(int pos=0;pos<8;pos++){
                    for(auto& c:keys){
                        if(c!=cur[pos]){
                            string new_cur=cur;
                            new_cur[pos]=c;
                            if(!visited.count(new_cur)&&cnt.count(new_cur)){
                                if(new_cur==end) return step;
                                visited.emplace(new_cur);
                                q.emplace(new_cur);
                            }
                        }
                    }
                }
            }
            step++;
        }
        return -1;
    }
};
双向BFS
class Solution {
public:
    string s,e;
    unordered_set<string> hashset;
    int ladderLength(string beginWord, string endWord, vector<string>& wordList) {
        s=beginWord,e=endWord;
         // 将所有 word 存入 set，如果目标单词不在 set 中，说明无解
        for(auto& w:wordList) hashset.insert(w);
        if(!hashset.count(endWord)) return 0;
        int ans=bfs();
        return ans==-1?0:ans+1;
    }
    int bfs(){
        // q1 代表从起点 beginWord 开始搜索（正向）
        // q2 代表从结尾 endWord 开始搜索（反向）
        queue<string> q1,q2;
        /*
         * m1 和 m2 分别记录两个方向出现的单词是经过多少次转换而来
         * e.g. 
         * m1 = {"abc":1} 代表 abc 由 beginWord 替换 1 次字符而来
         * m2 = {"xyz":3} 代表 xyz 由 endWord 替换 3 次字符而来
         */
        unordered_map<string,int> m1,m2;
        q1.emplace(s);
        q2.emplace(e);
        m1[s]=0;
        m2[e]=0;
        /*
         * 只有两个队列都不空，才有必要继续往下搜索
         * 如果其中一个队列空了，说明从某个方向搜到底都搜不到该方向的目标节点
         * e.g. 
         * 例如，如果 d1 为空了，说明从 beginWord 搜索到底都搜索不到 endWord，反向搜索也没必要进行了
         */
        while(!q1.empty()&&!q2.empty()){
            int t=-1;
            // 为了让两个方向的搜索尽可能平均，优先拓展队列内元素少的方向
            if(q1.size()<=q2.size()) t=update(q1,m1,m2);
            else t=update(q2,m2,m1);
            if(t!=-1) return t;
        }
        return -1;
    }
    // update 代表从 deque 中取出一个单词进行扩展，
    // cur 为当前方向的距离字典；other 为另外一个方向的距离字典
    int update(queue<string>& q,unordered_map<string,int>& m1,unordered_map<string,int>& m2){
        int size=q.size();
        while(size-->0){
            string cur=q.front();
            q.pop();
            int cur_size=cur.size();
            for(int pos=0;pos<cur_size;pos++){
                for(int j=0;j<26;j++){
                    string new_cur=cur;
                    new_cur[pos]='a'+j;
                    if(hashset.count(new_cur)){
                        // 如果该字符串在「当前方向」被记录过（拓展过），跳过即可
                        if(m1.count(new_cur)&&m1[new_cur]<=m1[cur]+1) continue;
                        // 如果该字符串在「另一方向」出现过，说明找到了联通两个方向的最短路
                        if(m2.count(new_cur)) return m1[cur]+1+m2[new_cur];
                        //否则加入队列
                        else {
                            q.emplace(new_cur);
                            m1[new_cur]=m1[cur]+1;
                        }
                    }
                }
            }
        }
        return -1;
    }
};
获得每个位上的数字
vector<int> nums;
while(x){
    nums.emplace_back(x%10);
    x/=10;
}
字符串转数字
string s="1234876";
int res=0;
for(int i=0;i<s.size();i++){
    res*=10;
    res+=s[i]-'0';
}
判断子序列
class Solution {
public:
    bool isSubsequence(string s, string t) {
        int n=s.size(),m=t.size();
        int i=0,j=0;
        while(i<n&&j<m){
            if(s[i]==t[j]) i++;
            j++;
        }
        return i==n;
    }
};
字母异位词
class Solution {
public:
    vector<int> findAnagrams(string s, string p) {
        vector<int> ans;
        unordered_map<char,int> need,window;
        for(auto& ch:p) need[ch]++;
        int left=0,right=0,valid=0;
        while(right<s.length()){
            char c=s[right++];
            if(need.count(c)){
                window[c]++;
                if(window[c]==need[c]) valid++;
            }
            if(right-left==p.length()){
                if(need.size()==valid) ans.emplace_back(left);
                char d=s[left++];
                if(need.count(d)){
                    if(window[d]==need[d]) valid--;
                    window[d]--;
                }
            }
        }
        return ans;
    }
};
KMP
class Solution {
public:
    int KMP(string haystack, string needle) {
        int n=haystack.size(),m=needle.size();
        if(m==0) return 0;
        haystack.insert(haystack.begin(),' ');
        needle.insert(needle.begin(),' ');
        vector<int> next(m+1);
        for(int i=2,j=0;i<=m;i++){
            while(j&&needle[i]!=needle[j+1]) j=next[j];
            if(needle[i]==needle[j+1]) j++;
            next[i]=j;
        }
        for(int i=1,j=0;i<=n;i++){
            while(j&&haystack[i]!=needle[j+1]) j=next[j];
            if(haystack[i]==needle[j+1]) j++;
            if(j==m) return i-m;
        }
        return -1;
    }
};
nsum
/* 注意：调用这个函数之前一定要先给 nums 排序 */
vector<vector<int>> nSumTarget(
    vector<int>& nums, int n, int start, int target) {

    int sz = nums.size();
    vector<vector<int>> res;
    // 至少是 2Sum，且数组大小不应该小于 n
    if (n < 2 || sz < n) return res;
    // 2Sum 是 base case
    if (n == 2) {
        // 双指针那一套操作
        int lo = start, hi = sz - 1;
        while (lo < hi) {
            int sum = nums[lo] + nums[hi];
            int left = nums[lo], right = nums[hi];
            if (sum < target) {
                while (lo < hi && nums[lo] == left) lo++;
            } else if (sum > target) {
                while (lo < hi && nums[hi] == right) hi--;
            } else {
                res.push_back({left, right});
                while (lo < hi && nums[lo] == left) lo++;
                while (lo < hi && nums[hi] == right) hi--;
            }
        }
    } else {
        // n > 2 时，递归计算 (n-1)Sum 的结果
        for (int i = start; i < sz; i++) {
            vector<vector<int>> 
                sub = nSumTarget(nums, n - 1, i + 1, target - nums[i]);
            for (vector<int>& arr : sub) {
                // (n-1)Sum 加上 nums[i] 就是 nSum
                arr.push_back(nums[i]);
                res.push_back(arr);
            }
            while (i < sz - 1 && nums[i] == nums[i + 1]) i++;
        }
    }
    return res;
}
多路归并
class Solution {
public:
    vector<vector<int>> kSmallestPairs(vector<int>& nums1, vector<int>& nums2, int k) {
        int n=nums1.size(),m=nums2.size();
        //if(n<m) return kSmallestPairs(nums2,nums1,k);
        vector<vector<int>> ans;
        static auto cmp=[&](pair<int,int>& u,pair<int,int>& v) {
            return nums1[u.first]+nums2[u.second]>nums1[v.first]+nums2[v.second];
        };
        priority_queue<pair<int,int>,vector<pair<int,int>>,decltype(cmp)> q(cmp);
        for(int i=0;i<min(k,n);i++) q.push({i,0});
        while(k-->0&&!q.empty()){
            auto [x,y]=q.top();
            q.pop();
            ans.push_back({nums1[x],nums2[y]});
            if(y+1<m) q.push({x,y+1});
        }
        return ans;
    }
};
[373. 查找和最小的 K 对数字 - 力扣（LeetCode）](https://leetcode.cn/problems/find-k-pairs-with-smallest-sums/)
切分字符串
        istringstream input(s);
        string temp="";
        vector<string> strs;
        string ans="";
        while(getline(input,temp,' ')) strs.emplace_back(temp);

//字符串分割函数
vector<string> split(string str, string pattern) {
    string::size_type pos;
    vector<string> result;
    str += pattern; //扩展字符串以方便操作
    int size = str.size();
    for (int i = 0; i < size; i++) {
        pos = str.find(pattern, i);
        if (pos < size) {
            string s = str.substr(i, pos - i);
            result.push_back(s);
            i = pos + pattern.size() - 1;
        }
    }
    return result;
}

自己的习惯写法,每找到符合的字符就起一个循环找到后面的.循环结束后将i放到结束的位置
class Solution {
public:
    int numDifferentIntegers(string word) {
        unordered_set<int> hashset;
        int n=word.size();
        for(int i=0;i<n;i++){
            if(isdigit(word[i])){
                int idx=i;
                while(idx<n){
                    if(!isdigit(word[idx])) break;
                    idx++;
                }
                if(idx==n-1) hashset.insert(stoi(word.substr(i,idx-i)));
                else hashset.insert(stoi(word.substr(i,idx-i)));
                i=idx;
            }
        }
        int ans=0;
        for(auto& w:hashset) ans++;
        return ans;
    }
};
--Pending 切分含不同分隔符的字符串


#include <iostream>
#include <vector>
#include <string>
using namespace std;
char *strsep(char **stringp, const char *delim)
{
    //判断stringp是否为空,提高程序的容错性
    char *s;
    const char *spanp;
    int c, sc;
    char *tok;
    if ((s = *stringp)== NULL)
        return (NULL);
    for (tok = s;;) {
        c = *s++;
        spanp = delim;
        do {
            if ((sc =*spanp++) == c) {
                if (c == 0)
                    s = NULL;
                else
                    s[-1] = 0;
                *stringp = s;
                return (tok);
            }
        } while (sc != 0);
    }
}
 
void pushToVec(std::vector<std::string>&obj,const char *param,std::string token)
{
    char *p = (char*)param;
    char *key_point;
    while(p)
    {
        while ( key_point = strsep(&p,token.c_str()))//关键字为c或d，它们连续出现了
        {
            //函数遇到token时，key_point指向token返回
            if (*key_point == 0)
                continue;
            else
                break;
        }
        if (key_point)
            obj.push_back(key_point);
    }
}
 
int main()
{
    vector<string> obj;
    string test("145,456,789,rtyy,http:www.baidu.com;");
    string token(",:.;");    //使用","号,":"号,"."号,";"做分隔符
    pushToVec(obj,test.c_str(),token);
    for (size_t i = 0;i< obj.size();i++)
    {
        cout<<obj[i]<<endl;
    }
    return 0;
}
倍增乘法
    long mul(long a,long b){
        long sum=0;
        while(b>0){
            if((b&1)==1) sum+=a;
            a+=a;
            b>>=1;
        }
        return sum;
    }
基础求余求商
一个较大的数不断%10，求余，可依次从个位开始得到每位数字。
一个数字不断/10，求商，可依次得到除去最后一位数后的数。
class Solution {
public:
    int alternateDigitSum(int n) {
        int ans=0,sign=1;
        while(n){
            ans+=n%10*sign;
            sign=-sign;
            n/=10;
        }
        return ans*-sign;
    }
};
处理 mod 运算
首先明确问题：由于计算机的编码方式，形如 (a * b) % base 这样的运算，乘法的结果可能导致溢出，我们希望找到一种技巧，能够化简这种表达式，避免溢出同时得到结果。
比如在二分查找中，我们求中点索引时用 (l+r)/2 转化成 l+(r-l)/2，避免溢出的同时得到正确的结果。
那么，说一个关于模运算的技巧吧，毕竟模运算在算法中比较常见：
(a * b) % k = (a % k)(b % k) % k
证明很简单，假设：
a = Ak +B；b = Ck + D
其中 A,B,C,D 是任意常数，那么：
ab = ACk^2 + ADk + BCk +BD
ab % k = BD % k
又因为：
a % k = B；b % k = D
所以：
(a % k)(b % k) % k = BD % k
综上，就可以得到我们化简求模的等式了。
换句话说，对乘法的结果求模，等价于先对每个因子都求模，然后对因子相乘的结果再求模。
递归快速幂
//递归快速幂
int qpow(int a, int n)
{
    if (n == 0)
        return 1;
    else if (n % 2 == 1)
        return qpow(a, n - 1) * a;
    else
    {
        int temp = qpow(a, n / 2);
        return temp * temp;
    }
}
非递归快速幂
//非递归快速幂
const int mod=(1e9+7);
    long long qpow(int x,int n){
        long long _n=n;
        if(_n<0) _n=-n;
        long long ans=1;
        long long a=x;
        while(_n){
            if(_n&1){
                ans=ans%mod*a%mod%mod;
            }
            a=a%mod*a%mod%mod;
            _n>>=1;
        }
        return _n>=0?ans:1/ans;
    }
数组指数幂
#define MOD 1337
class Solution {
public:
    int pow(int a,int n){
        int ans=1;
        while(n){
            if(n&1) ans=(long)ans*a%MOD;
            a=(long)a*a%MOD;
            n>>=1;
        }
        return ans;
    }
    int superPow(int a, vector<int>& b) {
        int ans=1;
        for(auto w:b) ans=(long)pow(ans,10)*pow(a,w)%MOD;
        return ans;
    }
};
矩阵快速幂
#include <cstdio>
#define MOD 1000000007
typedef long long ll;

struct matrix
{
    ll a1, a2, b1, b2;
    matrix(ll a1, ll a2, ll b1, ll b2) : a1(a1), a2(a2), b1(b1), b2(b2) {}
    matrix operator*(const matrix &y)
    {
        matrix ans((a1 * y.a1 + a2 * y.b1) % MOD,
                   (a1 * y.a2 + a2 * y.b2) % MOD,
                   (b1 * y.a1 + b2 * y.b1) % MOD,
                   (b1 * y.a2 + b2 * y.b2) % MOD);
        return ans;
    }
};

matrix qpow(matrix a, ll n)
{
    matrix ans(1, 0, 0, 1); //单位矩阵
    while (n)
    {
        if (n & 1)
            ans = ans * a;
        a = a * a;
        n >>= 1;
    }
    return ans;
}

int main()
{
    ll x;
    matrix M(0, 1, 1, 1);
    scanf("%lld", &x);
    matrix ans = qpow(M, x - 1);
    printf("%lld\n", (ans.a1 + ans.a2) % MOD);
    return 0;
}
矩阵乘法
#include <iostream>
#include <bits/stdc++.h>
using namespace std;

int main() {
    int x,y,z;
    cin>>x>>y>>z;
    vector<vector<int>> matrixA(x,vector<int>(y));
    vector<vector<int>> matrixB(y,vector<int>(z));
    vector<vector<int>> matrixC(x,vector<int>(z));
    for(int i=0;i<x;i++){
        for(int j=0;j<y;j++){
            cin>>matrixA[i][j];
        }
    }
    for(int i=0;i<y;i++){
        for(int j=0;j<z;j++){
            cin>>matrixB[i][j];
        }
    }
    for(int i=0;i<x;i++){
        for(int k=0;k<z;k++){
            for(int j=0;j<y;j++){
                matrixC[i][k]+=matrixA[i][j]*matrixB[j][k];
            }
        }
    }
    for(int i=0;i<x;i++){
        for(int k=0;k<z;k++){
            cout<<matrixC[i][k]<<" ";
        }
        cout<<endl;
    }
    return 0;
}
// 64 位输出请用 printf("%lld")
高精度加法
// 注意 A 和 B 是将两个数的每一位倒着放进了vector里面；
// C = A + B, A >= 0, B >= 0,也就是说A的长度要大于B；
vector<int> add(vector<int> &A, vector<int> &B)
{
    if (A.size() < B.size()) return add(B, A);
 
    vector<int> C;
    int t = 0;
    for (int i = 0; i < A.size(); i ++ )
    {
        t += A[i];
        if (i < B.size()) t += B[i];
        C.push_back(t % 10);
        t /= 10;
    }
 
    if (t) C.push_back(t);
    return C;
}

#include <iostream>
#include <vector>
#include <stack>
#include <algorithm>
using namespace std;

string add(string& s,string& t){
    if(s.size()<t.size()) return add(t,s);
    int n=s.size(),m=t.size();
    stack<int> stk;
    int sum=0;
    for(int i=0;i<n;i++){
        sum+=s[i]-'0';
        if(i<m) sum+=t[i]-'0';
        stk.emplace(sum%10);
        sum/=10;
    }
    if(sum>0) stk.emplace(sum);
    string ans="";
    while(!stk.empty()){
        ans+=to_string(stk.top());
        stk.pop();
    }
    return ans;
}

int main() {
    string s,t;
    getline(cin,s);
    getline(cin,t);
    reverse(s.begin(),s.end());
    reverse(t.begin(),t.end());
    string ans=add(s,t);
    cout<<ans<<endl;
    return 0;
}
// 64 位输出请用 printf("%lld")
高精度减法
// 注意 A 和 B 是将两个数的每一位倒着放进了vector里面；
// C = A - B, 满足A >= B, A >= 0, B >= 0
vector<int> sub(vector<int> &A, vector<int> &B)
{
    vector<int> C;
    int t=0;
    for (int i = 0, t = 0; i < A.size(); i ++ )
    {
        t = A[i] - t;
        if (i < B.size()) t -= B[i];
        C.push_back((t + 10) % 10);
        if (t < 0) t = 1;
        else t = 0;
    }
 
    while (C.size() > 1 && C.back() == 0) C.pop_back();//消除前导零
    return C;
}
高精度乘低精度
// 注意 A 和 B 是将两个数的每一位倒着放进了vector里面；
// C = A * b, A >= 0, b > 0
vector<int> mul(vector<int> &A, int b)
{
    vector<int> C;
    int t = 0;
    for (int i = 0; i < A.size() || t; i ++ )
    {
        if (i < A.size()) t += A[i] * b;
        C.push_back(t % 10);
        t /= 10;
    }
 
    return C;
}
高精度乘高精度
#include <iostream>
#include <string>
#include <thread>
#include <vector>
#include <algorithm>

using namespace std;


int main(){
  string num1,num2;
  cin>>num1>>num2;
  int n=num1.size(),m=num2.size();
  vector<int> res(n+m,0);
  reverse(num1.begin(),num1.end());
  reverse(num2.begin(),num2.end());
  for(int i=0;i<n;i++){
    int carr=0;
    for(int j=0;j<m;j++){
      res[i+j]+=(num1[i]-'0')*(num2[j]-'0')+carr;
      carr=res[i+j]/10;
      res[i+j]%=10;
    }
    res[i+m]+=carr;
  }
  int index=n+m-1;
  while(res[index]==0&&index>0) index--;
  for(int i=index;i>=0;i--) cout<<res[i];
  cout<<endl;
  return 0;
}

class Solution {
public:
    string multiply(string num1, string num2) {
        int n=num1.size(),m=num2.size();
        reverse(num1.begin(),num1.end());
        reverse(num2.begin(),num2.end());
        vector<int> res(n+m,0);
        for(int i=0;i<n;i++){
            int carr=0;
            for(int j=0;j<m;j++){
                res[i+j]+=(num1[i]-'0')*(num2[j]-'0')+carr;
                carr=res[i+j]/10;
                res[i+j]%=10;
            }
            res[i+m]+=carr;
        }
        int index=n+m-1;
        while(res[index]==0&&index>0) index--;
        string ans="";
        for(int i=index;i>=0;i--) ans+=res[i]+'0';
        return ans;
    }
};
高精度除以低精度
//注意vector A，B是将每个数的每一位倒着存储在A，B里面了
// A / b = C ... r, A >= 0, b > 0
vector<int> div(vector<int> &A, int b, int &r)
{
    vector<int> C;
    r = 0;
    for (int i = A.size() - 1; i >= 0; i -- )
    {
        r = r * 10 + A[i];
        C.push_back(r / b);
        r %= b;
    }
    reverse(C.begin(), C.end());
    while (C.size() > 1 && C.back() == 0) C.pop_back();
    return C;
}
高精度除以高精度
#include <iostream>
#include <string>
using namespace std;
bool judge(int* a,int* b,int len){ //判断len长度的 b 是否可以被 a 除  
    if(a[len]>0) return true; //如果 a 比 b 长, 一定可以除 
    for(int i=len-1;i>=0;i--){//从 a 的最高位开始比 
        if(a[i]>b[i]) return true;//除去相等位的最高位大于b,说明a比b大,可以除 
        else if(a[i]<b[i]) return false;//除去相等位的最高位小于b,说明a比b小，不可以除 
    }
    return true;//a和b完全一样,可以除 
}
int main(){
    string a_s,b_s;
    int a[521]={0},b[521]={0},ans[521]={0};
    int i,j,len_a,len_b,len;
    cin>>a_s>>b_s;
    
    if(b_s=="0"){//除数不能为0 
        cout<<"除数不能为0"<<endl;
        return 0; 
    }
    
    len_a=a_s.length();//计算 a和 b的长度 
    len_b=b_s.length();
    len=len_a-len_b; //结果最开始的下标 
    
    for(i=0;i<len_a;i++) a[i]=a_s[len_a-1-i]-'0';//字符型转int型 
    for(i=0;i<len_b;i++) b[i]=b_s[len_b-1-i]-'0';
    
    for(i=len_a-len_b;i>=0;i--){
        while(judge(a+i,b,len_b)){//当a可以被b减的时候一直进行，直到不能被减,即得到最终的商 
            ans[i]++; //记录a被b减的次数，即为除法的结果 
            for(j=0;j<=len_b-1;j++){//高精度减法的实现方法 
                if(a[i+j]<b[j]){
                    a[i+j+1]--;
                    a[i+j]+=10;
                }
                a[i+j]-=b[j];
            }
        }
    }
    
    while(a[len_a]==0&&len_a>0) len_a--;//去掉前缀无用的零 
    while(ans[len]==0&&len>0) len--;
    
    for(i=len;i>=0;i--) cout<<ans[i];//输出结果 
    if(len<0) cout<<"0";//当被除数短于除数时,len<0不进行上一条语句,单独输出一个零 
    if(len_a>1||a[0]>0){//a最后没有减完的部分成为余数，余数为0就不输出 
        cout<<"余";
        for(i=len_a;i>=0;i--) cout<<a[i];
    } 
}


原地哈希
//寻找数组中重复的元素
class Solution {
public:
    vector<int> findDuplicates(vector<int>& nums) {
        /*
        设定这样一个函数，每次访问一个元素，都去查看这个元素的值的-1的位置的下标，第一次访问，将这个下标的元素的值变为负数，第二次访问发现是负数，将这个元素加入结果
        */
        const int n=nums.size();
        vector<int> ans;
        for(auto& num:nums){
            if(nums[abs(num)-1]>0) nums[abs(num)-1]*=-1;
            else ans.emplace_back(abs(num)); 
        }
        return ans;
    }
};

题目：给你一个未排序的整数数组 
nums ，请你找出其中没有出现的最小的正整数。
请你实现时间复杂度为
O(n)并且只使用常数级别额外空间的解决方案。

将所有的负数先赋值为最大，避免干扰。
遍历判断是该数（n）绝对值否在数组范围内（0，nums.size()），然后标记 num[n-1]的最高位。（取绝对值为了排除最高位的干扰，因为最高位已经不代表正负了，而代表该数所在数组下标是否被标记）
再次遍历判断最高位是否被标记，未标记就代表 该下标+1 这个数未出现未出现

class Solution {
public:
    int firstMissingPositive(vector<int>& nums) {
        int len = nums.size();
        for(auto &n:nums)
        {
            if(n<=0)
            n=INT_MAX;
        }
        for(auto n:nums)
        {
           int c = abs(n);
           if(c<=len&&nums [c-1] > 0){
                    nums [c-1] *=-1; 
           }
        }
        for(int i=0;i<len;i++){
            if(nums[i]>=0){
                return i+1;
            }
        }
        return len+1;
    }
};
位运算模板
将一个数每次右移一位，取最低位的值做比较
class Solution {
public:
    bool hasAlternatingBits(int n) {
        int prev=1&n;
        while(n){
            int cur=1&(n>>1);
            if(cur==prev) return false;
            n=n>>1;
            prev=cur;
        }
        return true;
    }
};

用字符串翻转二进制指定区域的位
void reverse(string& s,int m,int n){
    intleft=s.length()-m-n,right=s.length()-1-m;
   while(left<right){
       swap(s[left],s[right]);
        left++;
        right--;
    }
}

int main(){
    uint32_tt=0xF80AB021;
    bitset<32>bit2(t);
   cout<<bit2<<endl;
    strings=bit2.to_string();
    reverse(s,5,5);
   cout<<s<<endl;
    return 0;
}

取指定位的值

int get(uint32_t t,int p){
    bitset<32>bit(t);
    inttem=t&(1<<p-1);
    return tem;
}
取指定位是1还是0

int get(uint32_t t,int p){
    bitset<32>bit(t);
    inttem=1&(t>>p-1);
    return tem;
}

二进制逆序
unsigned short a = 34520;
a = ((a & 0xAAAA)>> 1) | ((a & 0x5555) << 1); 
//奇偶位交换(从0开始的),奇数位右移(a& 0xAAAA) >> 1), 偶数位左移(a & 0x5555)<< 1) 
a = ((a & 0xCCCC) >> 2) | ((a & 0x3333) << 2);
//每两位交换,也是通过前面两位右移,后面两位左移实现的
a = ((a & 0xF0F0) >> 4) | ((a & 0x0F0F) << 4);
//每四位交换 
a = ((a & 0xFF00) >> 8) | ((a & 0x00FF)<< 8);
//每八位交换
//获得int型最大值
int ans=(1<<31);
//不知道int占几个字节的时候
int test=((unsigned int) - 1) >> 1;
//获得int型最小值
int min=(1<<31);
//获得long类型最大值
long max_long=((unsigned long)-1)>>1;
//获得long最小值
long min_long=((long)1<<63);
//乘以4运算 左移几位就是乘2的多少次方
int n=0x2;
int a2=n<<2;
//除以2运算
a2=a2>>1;
//判断一个数的奇偶性
bool det=(a2&1)==1;
//不用临时变量交换两个数
int a=21,b=37;
a^=b;
b^=a;
a^=b;
//判断符号是否相同
int a22=-8,a23=9;
bool deter1=(a22^a23)>=0;
//从低位到高位,取一个数的第m位
int m=3;
int getbit=(a23>>m-1)&1;
//从低位到高位,将一个数的第m位置1
a23=a23|(1<<(m-1));
//从低位到高位,将一个数的第m位置0
m=m&(~(1<<(m-1)));
//位操作交换符号
int neg=~a23+1;
//求绝对值
int i= a22>>31;
int abs=i==0?a22:(~a22+1);
//位操作进行高低位交换
unsigned short aa = 34520;
aa=(aa>>8)|(aa<<8);
四则运算
#include<iostream>
#include<string>
#include<vector>
using namespace std;

int compute(string& s, int left, int right){
    char op = '+'; //默认加开始
    int num = 0;
    vector<int> st;
    for(int i = left; i <= right; i++){
        if(isdigit(s[i])) //数字
            num = num * 10 + s[i] - '0'; //计算该部分数字总和
        if(s[i] == '{' || s[i] == '[' || s[i] == '('){ //进入左括号
            int layer = 0; //统计左括号层数
            int j = i;
            while(j <= right){ //遍历到右边
                if(s[j] == '}' || s[j] == ']' || s[j] == ')'){
                    layer--; //遇到右括号层数递减
                    if(layer == 0) //直到层数为0
                        break;
                }
                else if(s[j] == '{' || s[j] == '[' || s[j] == '(') layer++;
                j++;
            }
            num = compute(s, i + 1, j - 1); //递归计算括号中的部分
            i = j + 1;
        }
        if(!isdigit(s[i]) || i == right){ //遇到运算符或者结尾
            switch(op){ //根据运算符开始计算.加减法,先进栈,乘除法,立刻算
                case '+': st.push_back(num); break; //加减法加入到末尾
                case '-': st.push_back(-num); break;
                case '*': st.back() *= num; break; //乘除法与末尾计算
                case '/': st.back() /= num; break;
            }
            op = s[i]; //修改为下一次的运算符
            num = 0;
        }
    }
    int res = 0; 
    for(int x : st) //累加和
        res += x;
    return res;
}
int main(){
    string s;
    while(cin >> s){
        cout << compute(s, 0, s.length() - 1) << endl;
    }
    return 0;
}

逆波兰表达式
class Solution {
public:
    int evalRPN(vector<string>& tokens) {
        stack<int> stk;
        for(auto& str:tokens){
            if(str=="+"||str=="-"||str=="*"||str=="/"){
                int num1=stk.top();
                stk.pop();
                int num2=stk.top();
                stk.pop();
                if(str=="+") stk.push(num2+num1);
                if(str=="-") stk.push(num2-num1);
                if(str=="*") stk.push(num2*num1);
                if(str=="/") stk.push(num2/num1);
            }
            else stk.push(stoi(str));
        }
        int result=stk.top();
        return result;
    }
};
子矩阵的和
S[i, j] = 第i行j列格子左上部分所有元素的和（也就是矩阵前缀和）
矩阵前缀和的求法：S[i, j] = S[i-1, j] + s[i, j-1] -s[i-1, j-1]
以(x1, y1)为左上角，(x2, y2)为右下角的子矩阵的和为：
S[x2, y2] - S[x1 - 1, y2] - S[x2, y1 - 1] + S[x1 - 1, y1 - 1]
前缀和
class NumArray {
    // 前缀和数组
    private int[] preSum;

    /* 输入一个数组，构造前缀和 */
    public NumArray(int[] nums) {
        // preSum[0] = 0，便于计算累加和
        preSum = new int[nums.length + 1];
        // 计算 nums 的累加和
        for (int i = 1; i < preSum.length; i++) {
            preSum[i] = preSum[i - 1] + nums[i - 1];
        }
    }
    
    /* 查询闭区间 [left, right] 的累加和 */
    public int sumRange(int left, int right) {
        return preSum[right + 1] - preSum[left];
    }
}
带前缀的随机选择
取随机数
一般性：rand() % (b-a+1)+ a ;    就表示  a~b 之间的一个随机整数。
class Solution {
    vector<int> presum;
public:
    Solution(vector<int>& w) {
        presum.assign(w.size()+1,0);
        presum[0]=0;
        for(int i=1;i<presum.size();i++) presum[i]=w[i-1]+presum[i-1];
    }

    int getLeftbounder(vector<int>& nums,int target){
        int left=0,right=nums.size()-1;
        while(left<right){
            int mid=left+(right-left)/2;
            if(nums[mid]>=target) right=mid;
            else if(nums[mid]<target) left=mid+1;
        }
        return left-1;
    }
    
    int pickIndex() {
        int target=rand()%(presum[presum.size()-1])+1;
        return getLeftbounder(presum,target);
    }
};

/**
 * Your Solution object will be instantiated and called as such:
 * Solution* obj = new Solution(w);
 * int param_1 = obj->pickIndex();
 */
差分数组
// 差分数组工具类
class Difference {
    // 差分数组
    private int[] diff;
    
    /* 输入一个初始数组，区间操作将在这个数组上进行 */
    public Difference(int[] nums) {
        assert nums.length > 0;
        diff = new int[nums.length];
        // 根据初始数组构造差分数组
        diff[0] = nums[0];
        for (int i = 1; i < nums.length; i++) {
            diff[i] = nums[i] - nums[i - 1];
        }
    }

    /* 给闭区间 [i, j] 增加 val（可以是负数）*/
    public void increment(int i, int j, int val) {
        diff[i] += val;
        if (j + 1 < diff.length) {
            diff[j + 1] -= val;
        }
    }

    /* 返回结果数组 */
    public int[] result() {
        int[] res = new int[diff.length];
        // 根据差分数组构造结果数组
        res[0] = diff[0];
        for (int i = 1; i < diff.length; i++) {
            res[i] = res[i - 1] + diff[i];
        }
        return res;
    }
}

这样构造差分数组 diff，就可以快速进行区间增减的操作，如果你想对区间 
nums[i..j] 的元素全部加 3，那么只需要让 diff[i] += 3，然后再让 diff[j+1] -= 3 即可
双指针算法
for (int i = 0, j = 0; i < n; i ++ )
{
    while (j < i && check(i, j)) j ++ ;
 
    // 具体问题的逻辑
}
常见问题分类：
    (1) 对于一个序列，用两个指针维护一段区间
    (2) 对于两个序列，维护某种次序，比如归并排序中合并两个有序序列的操作
双指针原地修改 
快慢指针（同向指针）
int removeDuplicates(int[] nums) {
    if (nums.length == 0) {
        return 0;
    }
    int slow = 0, fast = 0;
    while (fast < nums.length) {
        if (nums[fast] != nums[slow]) {
            slow++;
            // 维护 nums[0..slow] 无重复
            nums[slow] = nums[fast];
        }
        fast++;
    }
    // 数组长度为索引 + 1
    return slow + 1;
}

双指针查找 左右指针（相向指针）
int[] twoSum(int[] nums, int target) {
    // 一左一右两个指针相向而行
    int left = 0, right = nums.length - 1;
    while (left < right) {
        int sum = nums[left] + nums[right];
        if (sum == target) {
            // 题目要求的索引是从 1 开始的
            return new int[]{left + 1, right + 1};
        } else if (sum < target) {
            left++; // 让 sum 大一点
        } else if (sum > target) {
            right--; // 让 sum 小一点
        }
    }
    return new int[]{-1, -1};
}
双指针反转数组
void reverseString(char[] s) {
    // 一左一右两个指针相向而行
    int left = 0, right = s.length - 1;
    while (left < right) {
        // 交换 s[left] 和 s[right]
        char temp = s[left];
        s[left] = s[right];
        s[right] = temp;
        left++;
        right--;
    }
}
双指针回文串判断
// 在 s 中寻找以 s[l] 和 s[r] 为中心的最长回文串
String palindrome(String s, int l, int r) {
    // 防止索引越界
    while (l >= 0 && r < s.length()
            && s.charAt(l) == s.charAt(r)) {
        // 双指针，向两边展开
        l--; r++;
    }
    // 返回以 s[l] 和 s[r] 为中心的最长回文串
    return s.substring(l + 1, r);
}
String longestPalindrome(String s) {
    String res = "";
    for (int i = 0; i < s.length(); i++) {
        // 以 s[i] 为中心的最长回文子串
        String s1 = palindrome(s, i, i);
        // 以 s[i] 和 s[i+1] 为中心的最长回文子串
        String s2 = palindrome(s, i, i + 1);
        // res = longest(res, s1, s2)
        res = res.length() > s1.length() ? res : s1;
        res = res.length() > s2.length() ? res : s2;
    }
    return res;
}
滑动窗口
/* 滑动窗口算法框架 */
void slidingWindow(string s) {
    unordered_map<char, int> window;
    
    int left = 0, right = 0;
    while (right < s.size()) {
        // c 是将移入窗口的字符
        char c = s[right];
        // 增大窗口
        right++;
        // 进行窗口内数据的一系列更新
        ...

        /*** debug 输出的位置 ***/
        printf("window: [%d, %d)\n", left, right);
        /********************/
        
        // 判断左侧窗口是否要收缩
        while (window needs shrink) {
            // d 是将移出窗口的字符
            char d = s[left];
            // 缩小窗口
            left++;
            // 进行窗口内数据的一系列更新
            ...
        }
    }
}


string minWindow(string s, string t) {
    unordered_map<char, int> need, window;
    for (char c : t) need[c]++;

    int left = 0, right = 0;
    int valid = 0;
    // 记录最小覆盖子串的起始索引及长度
    int start = 0, len = INT_MAX;
    while (right < s.size()) {
        // c 是将移入窗口的字符
        char c = s[right];
        // 扩大窗口
        right++;
        // 进行窗口内数据的一系列更新
        if (need.count(c)) {
            window[c]++;
            if (window[c] == need[c])
                valid++;
        }

        // 判断左侧窗口是否要收缩
        while (valid == need.size()) {
            // 在这里更新最小覆盖子串
            if (right - left < len) {
                start = left;
                len = right - left;
            }
            // d 是将移出窗口的字符
            char d = s[left];
            // 缩小窗口
            left++;
            // 进行窗口内数据的一系列更新
            if (need.count(d)) {
                if (window[d] == need[d])
                    valid--;
                window[d]--;
            }                    
        }
    }
    // 返回最小覆盖子串
    return len == INT_MAX ?
        "" : s.substr(start, len);
}


Rabin-Karp 算法
字符串匹配算法  在文本串 txt 中搜索模式串 pat 的起始索引
// Rabin-Karp 指纹字符串查找算法
int rabinKarp(String txt, String pat) {
    // 位数
    int L = pat.length();
    // 进制（只考虑 ASCII 编码）
    int R = 256;
    // 取一个比较大的素数作为求模的除数
    long Q = 1658598167;
    // R^(L - 1) 的结果
    long RL = 1;
    for (int i = 1; i <= L - 1; i++) {
        // 计算过程中不断求模，避免溢出
        RL = (RL * R) % Q;
    }
    // 计算模式串的哈希值，时间 O(L)
    long patHash = 0;
    for (int i = 0; i < pat.length(); i++) {
        patHash = (R * patHash + pat.charAt(i)) % Q;
    }
    
    // 滑动窗口中子字符串的哈希值
    long windowHash = 0;
    
    // 滑动窗口代码框架，时间 O(N)
    int left = 0, right = 0;
    while (right < txt.length()) {
        // 扩大窗口，移入字符
        windowHash = ((R * windowHash) % Q + txt.charAt(right)) % Q;
        right++;

        // 当子串的长度达到要求
        if (right - left == L) {
            // 根据哈希值判断是否匹配模式串
            if (windowHash == patHash) {
                // 当前窗口中的子串哈希值等于模式串的哈希值
                // 还需进一步确认窗口子串是否真的和模式串相同，避免哈希冲突
                if (pat.equals(txt.substring(left, right))) {
                    return left;
                }
            }
            // 缩小窗口，移出字符
            windowHash = (windowHash - (txt.charAt(left) * RL) % Q + Q) % Q;
            // X % Q == (X + Q) % Q 是一个模运算法则
            // 因为 windowHash - (txt[left] * RL) % Q 可能是负数
            // 所以额外再加一个 Q，保证 windowHash 不会是负数

            left++;
        }
    }
    // 没有找到模式串
    return -1;
}

区间
class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        vector<vector<int>> ans;
        int left=newInterval[0];
        int right=newInterval[1];
        bool placed=false;
        for(auto& interval: intervals){
            //插入的在当前区间左边无交集
            if(right<interval[0]){
                //如果插入的还没有计入结果，将标志位置为1，加入结果
                if(!placed){
                    ans.push_back({left,right});
                    placed=true;
                }
                //插入的已经计入结果，将当前区间加入结果
                ans.push_back(interval);
            }
            //插入的在当前区间右边无交集，将当前区间加入结果
            else if(left>interval[1]){
                ans.push_back(interval);
            }
            //有交集，求并集，这样插入的区间就变成了一个大的并集，后续继续跟其他区间比较
            else{
                left=min(left,interval[0]);
                right=max(right,interval[1]);
            }
        }
        //有可能跟大并集或者插入的一直都没有找到在它们右边的区间，那就循环结束后将其加入结果
        if(!placed){
            ans.push_back({left,right});
        }
        return ans;
    }
};
合并区间
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        vector<vector<int>> ans;
        sort(intervals.begin(), intervals.end());
        for(int i=0;i<intervals.size();i++){
            int L=intervals[i][0];
            int R=intervals[i][1];
            if(ans.empty()||ans.back()[1]<L){
                ans.push_back({L,R});
            }
            else{
                ans.back()[1]=max(R,ans.back()[1]);
            }
        }
        return ans;
    }
};
保序离散化
vector<int> alls; // 存储所有待离散化的值
sort(alls.begin(), alls.end()); // 将所有值排序
alls.erase(unique(alls.begin(), alls.end()), alls.end());   // 去掉重复元素
 
// 二分求出x对应的离散化的值
int find(int x) // 找到第一个大于等于x的位置
{
    int l = 0, r = alls.size() - 1;
    while (l < r)
    {
        int mid = l + r >> 1;
        if (alls[mid] >= x) r = mid;
        else l = mid + 1;
    }
    return r + 1; // 映射到1, 2, ...n
}
非保序离散化
unordered_map<int,int> mp;//增删改查的时间复杂度是 O(1)
int res;
int find(int x)
{
    if(mp.count(x)==0) return mp[x]=++res;
    return mp[x];
}
（ST表查询区间最值） RMQ
//以查询最大值为例
状态表示： 集合：f(i,j)表示从位置i开始长度为2^j的区间的最大值；
           属性：MAX
状态转移： f(i,j)=max(f(i,j-1),f(i+(1<<(j-1)),j-1));
           含义：把区间[i,i+2^j],分成两半，[i,i+2^(j-1)]和[i+(1<<(j-1)),2^j],整个区间最大值就是这两段区间最大值的最大值
const int N=2e5+7,M=20;
int dp[N][M]; //存储区间最大值
int a[N];//存放每个点的值
//dp求从位置i开始长度为2^j的区间的最大值
for(int j=0;j<M;j++)
{
    for(int i=1;i+(1<<j)-1<=n;i++)
    {
        if(!j) dp[i][j]=a[i];
        else dp[i][j]=max(dp[i][j-1],dp[i+(1<<(j-1))][j-1]);
    }
}
//求任意区间的最大值；（可以预处理log）
int res=log(b-a+1)/log(2);
cout <<max(dp[a][res],dp[b-(1<<res)+1][res])<<endl;
}
回文数
class Solution {
public:
    bool isPalindrome(int x) {
        if(x<0||(x%10==0&&x!=0)) return false;
        int revertX=0;
        while(x>revertX){
            revertX=revertX*10+x%10;
            x/=10;
        }
        return x==revertX||x==revertX/10;
    }
};
图
二分图
染色法
int n;      // n表示点数
int h[N], e[M], ne[M], idx;     // 邻接表存储图
int color[N];       // 表示每个点的颜色，-1表示未染色，0表示白色，1表示黑色
 
// 参数：u表示当前节点，c表示当前点的颜色
bool dfs(int u, int c)
{
    color[u] = c;
    for (int i = h[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        if (color[j] == -1)
        {
            if (!dfs(j, !c)) return false;
        }
        else if (color[j] == c) return false;
    }
 
    return true;
}
 
bool check()
{
    memset(color, -1, sizeof color);
    bool flag = true;
    for (int i = 1; i <= n; i ++ )
        if (color[i] == -1)
            if (!dfs(i, 0))
            {
                flag = false;
                break;
            }
    return flag;
}
并查集
class UF {
  int _count;
  vector<int> parent;
  vector<int> size;

public:
    //n为连通图中节点个数
  UF(int n) {
    _count = n;
    parent.resize(n);
    size.resize(n);
    for (int i = 0; i < n; i++) {
      parent[i] = i;
      size[i] = 1;
    }
  }
  int find(int x) {
    if (parent[x] != x)
      parent[x] = find(parent[x]);
    return parent[x];
  }
  void _union(int p, int q) {
    int rootP = find(p), rootQ = find(q);
    if (rootP == rootQ)
      return;
    if (size[rootP] > size[rootQ]) {
      parent[rootQ] = rootP;
      size[rootP] += size[rootQ];
    } else {
      parent[rootP] = rootQ;
      size[rootQ] += size[rootP];
    }
    _count--;
  }
  bool connected(int p, int q) {
    int rootP = find(p), rootQ = find(q);
    return rootP == rootQ;
  }
  int count() { return _count; }
};
邻接表
对于无向图，建立邻接表是就看成是双向的
        for (auto& edge: edges) {            
            int u = edge[0], v = edge[1];            
            graph[u].emplace_back(v);            
            graph[v].emplace_back(u);        
        }
DFS
int dfs(int u)
{
    st[u] = true; // st[u] 表示点u已经被遍历过

    for (int i = h[u]; i != -1; i = ne[i])
    {
        int j = e[i];
        if (!st[j]) dfs(j);
    }
}
BFS
// 计算从起点 start 到终点 target 的最近距离
int BFS(Node start, Node target) {
    Queue<Node> q; // 核心数据结构
    Set<Node> visited; // 避免走回头路
    
    q.offer(start); // 将起点加入队列
    visited.add(start);
    int step = 0; // 记录扩散的步数

    while (q not empty) {
        int sz = q.size();
        /* 将当前队列中的所有节点向四周扩散 */
        for (int i = 0; i < sz; i++) {
            Node cur = q.poll();
            /* 划重点：这里判断是否到达终点 */
            if (cur is target)
                return step;
            /* 将 cur 的相邻节点加入队列 */
            for (Node x : cur.adj()) {
                if (x not in visited) {
                    q.offer(x);
                    visited.add(x);
                }
            }
        }
        /* 划重点：更新步数在这里 */ 最短路徑
        step++;
    }
}
拓扑排序
bool topsort()
{
   // inv存储点的入度
    for(int i=1;i<=n;i++)
    {
        if(inv[i]==0) q.push(i);
    }
    while(!q.empty())
    {
        int res=q.front();
        q.pop();
        p.push(res);
        for(int i=h[res];i!=-1;i=ne[i])
        {
            int j=e[i];
            inv[j]--;
            if(inv[j]==0) q.push(j);
        }
    }
    if(p.size()==n) return true; //如果所有点都入队，说明存在拓扑序
    else return false;
}

单源最短路，常用算法有：
dijkstra，只有所有边的权值为正时才可以使用。在稠密图上的时间复杂度是 O(n^2)，稀疏图上和堆优化版过后的时间复杂度是一样的为O(mlogn)。
spfa，不论边权是正的还是负的，都可以做。算法平均时间复杂度是 O(km)，k是常数。网格图以及过于稠密的图尽量不要使用；

多源最短路：一般用floyd算法。代码很短，三重循环，时间复杂度是 O(n^3)。
朴素版Dijkstra
int g[N][N];  // 存储每条边
int dist[N];  // 存储1号点到每个点的最短距离
bool st[N];   // 存储每个点的最短路是否已经确定
 
// 求1号点到n号点的最短路，如果不存在则返回-1
int dijkstra()
{
    memset(dist, 0x3f, sizeof dist);
    dist[1] = 0;
 
    for (int i = 0; i < n - 1; i ++ )
    {
        int t = -1;     // 在还未确定最短路的点中，寻找距离最小的点
        for (int j = 1; j <= n; j ++ )
            if (!st[j] && (t == -1 || dist[t] > dist[j]))
                t = j;
 
        // 用t更新其他点的距离
        for (int j = 1; j <= n; j ++ )
            dist[j] = min(dist[j], dist[t] + g[t][j]);
 
        st[t] = true;
    }
 
    if (dist[n] == 0x3f3f3f3f) return -1;
    return dist[n];
}
堆优化版Dijkstra
typedef pair<int, int> PII;
 
int n;      // 点的数量
int h[N], w[N], e[N], ne[N], idx;       // 邻接表存储所有边
int dist[N];        // 存储所有点到1号点的距离
bool st[N];     // 存储每个点的最短距离是否已确定
 
// 求1号点到n号点的最短距离，如果不存在，则返回-1
int dijkstra()
{
    memset(dist, 0x3f, sizeof dist);
    dist[1] = 0;
    priority_queue<PII, vector<PII>, greater<PII>> heap;
    heap.push({0, 1});      // first存储距离，second存储节点编号
 
    while (heap.size())
    {
        auto t = heap.top();
        heap.pop();
 
        int ver = t.second, distance = t.first;
 
        if (st[ver]) continue;
        st[ver] = true;
 
        for (int i = h[ver]; i != -1; i = ne[i])
        {
            int j = e[i];
            if (dist[j] > distance + w[i])
            {
                dist[j] = distance + w[i];
                heap.push({dist[j], j});
            }
        }
    }
 
    if (dist[n] == 0x3f3f3f3f) return -1;
    return dist[n];
}
朴素版spfa


其中数组模拟的循环队列可以用STL里面的queue代替；
 
int n, m;
int dist[N], q[N];      // dist表示每个点到起点的距离, q 是队列
int h[N], e[M], v[M], ne[M], idx;       // 邻接表
bool st[N];     // 存储每个点是否在队列中
 
void add(int a, int b, int c)
{
    e[idx] = b, v[idx] = c, ne[idx] = h[a], h[a] = idx++;
}
 
void spfa()
{
    int hh = 0, tt = 0;
    for (int i = 1; i <= n; i++) dist[i] = INF;
    dist[1] = 0;
    q[tt++] = 1, st[1] = 1;
    while (hh != tt)
    {
        int t = q[hh++];
        st[t] = 0;
        if (hh == n) hh = 0;
        for (int i = h[t]; i != -1; i = ne[i])
            if (dist[e[i]] > dist[t] + v[i])
            {
                dist[e[i]] = dist[t] + v[i];
                if (!st[e[i]])
                {
                    st[e[i]] = 1;
                    q[tt++] = e[i];
                    if (tt == n) tt = 0;
                }
            }
    }
}
加SFA优化版的spfa
void spfa(int root,int dist[])
{
    memset(dist,0x3f,sizeof dis);
    dist[root] = 0;
    memset(st, false, sizeof st);
    deque<int> q;
    q.push_back(root);
    st[root]=true;
    while (q.size())
    {
        int res=q.front();
        q.pop_front();
        st[res]=false;
        for(int i=h[res];i!=-1;i=ne[i])
        {
            int j=e[i];
            if(dist[j]>dist[res]+w[i])
            {
                dist[j]=dist[res]+w[i];
                if(!st[j])
                {
                    st[j]=true;
                    if(dist[j]>dist[q.front()]) q.push_back(j);
                    else q.push_front(j);
                }
            }
        }
    }
}
floyd算法
 
int n, m;
int d[N][N];    // 存储两点之间的最短距离
 
int main()
{
    cin >> m >> n;
    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            d[i][j] = i == j ? 0 : INF;
    for (int i = 0; i < m; i++)
    {
        int a, b, c;
        cin >> a >> b >> c;
        d[a][b] = d[b][a] = min(c, d[a][b]);
    }
    // floyd 算法核心
    for (int k = 1; k <= n; k++)
        for (int i = 1; i <= n; i++)
            for (int j = 1; j <= n; j++)
                d[i][j] = min(d[i][j], d[i][k] + d[k][j]);
    cout << d[1][n] << endl;
    return 0;
}
最小生成树
最小生成树   ：  prim算法  kruskal算法
适用于无向图；两个算法都可以求最小生成树，最小生成森林，以及树或者森林中边的权重最大的一条边；一般处理有关连通块的生成树的题目时，用kruskal算法加上一些并查集的操作，bfs/dfs处理；其他情况两种算法一般都能够处理
次小生成树 定义:给一个带权的图,把图的所有生成树按权值从小到大排序，第二小的称为次小生成树。
方法1:先求最小生成树，再枚举删去最小生成树中的边求解。时间复杂度。O(mlogm + nm)
方法2:先求最小生成树，然后依次枚举非树边,然后将该边加入树中,同时从树中去掉一条边， 使得最终的图仍是一
棵树。则一定可以求出次小生成树。
设T为图G的一棵生成树，对于非树边a和树边b,插入边a,并删除边b的操作记为(+a, -b)。
如果T+a-b之后，仍然是一棵生成树， 称(+a,-b)是T的一 个可行交换。
称由T进行一次可行变换所得到的新的生成树集合称为T的邻集。
定理:次小生成树一定在最小生成树的邻集中。
prim算法
int n;      // n表示点数
int g[N][N];        // 邻接矩阵，存储所有边
int dist[N];        // 存储其他点到当前最小生成树的距离
bool st[N];     // 存储每个点是否已经在生成树中
 
 
// 如果图不连通，则返回INF(值是0x3f3f3f3f), 否则返回最小生成树的树边权重之和
int prim()
{
    memset(dist, 0x3f, sizeof dist);
 
    int res = 0;
    for (int i = 0; i < n; i ++ )
    {
        int t = -1;
        for (int j = 1; j <= n; j ++ )
            if (!st[j] && (t == -1 || dist[t] > dist[j]))
                t = j;
 
        if (i && dist[t] == INF) return INF;
 
        if (i) res += dist[t];
        st[t] = true;
 
        for (int j = 1; j <= n; j ++ ) dist[j] = min(dist[j], g[t][j]);
    }
 
    return res;
}
kruskal算法
int n, m;       // n是点数，m是边数
int p[N];       // 并查集的父节点数组
 
struct Edge     // 存储边
{
    int a, b, w;
 
    bool operator< (const Edge &W)const
    {
        return w < W.w;
    }
}edges[M];
 
int find(int x)     // 并查集核心操作
{
    if (p[x] != x) p[x] = find(p[x]);
    return p[x];
}
 
int kruskal()
{
    sort(edges, edges + m);
 
    for (int i = 1; i <= n; i ++ ) p[i] = i;    // 初始化并查集
 
    int res = 0, cnt = 0;
    for (int i = 0; i < m; i ++ )
    {
        int a = edges[i].a, b = edges[i].b, w = edges[i].w;
 
        a = find(a), b = find(b);
        if (a != b)     // 如果两个连通块不连通，则将这两个连通块合并
        {
            p[a] = b;
            res += w;
            cnt ++ ;
        }
    }
 
    if (cnt < n - 1) return INF;
    return res;
}
动态规划
0-1背包
即数组中的元素不可重复使用，nums放在外循环，target在内循环，且内循环倒序；
for num in nums:
        for i in range(target, nums-1, -1):

完全背包
即数组中的元素可重复使用，nums放在外循环，target在内循环。且内循环正序。
for num in nums:
        for i in range(nums, target+1):

如果求组合数就是外层for循环遍历物品，内层for遍历背包。
如果求排列数就是外层for遍历背包，内层for循环遍历物品。
组合问题
需考虑元素之间的顺序，需将target放在外循环，将nums放在内循环。
for i in range(1, target+1):
        for num in nums:

如果求组合数就是外层for循环遍历物品，内层for遍历背包。
如果求排列数就是外层for遍历背包，内层for循环遍历物品。
状压DP
集合是可以转化为二进制的,而二进制又可以转化成数字

首先二进制与集合是可以转换的，比如二进制 10011，从高到低的比特位是 43210，用 1 表示这个比特位出现在集合中，0 表示不在集合中，那么 10011 就表示集合 {0,1,4}。
知道了这一点， mask >> d & 1 就是看比特位 d 上的数字是 0 还是 1，如果是 0 就表示 d 不在 mask 中。
mask | (1 << d) 就是把比特位 d 变成 1，也就是把 d 加到 mask 中。

[SCOI2005] 互不侵犯
题目描述
在N×N的棋盘里面放K个国王，使他们互不攻击，共有多少种摆放方案。国王能攻击到它上下左右，以及左上左下右上右下八个方向上附近的各一个格子，共8个格子。
注：数据有加强（2018/4/25）
输入格式
只有一行，包含两个数N，K （ 1 <=N <=9, 0 <= K <= N * N）
输出格式
所得的方案数
样例 #1
样例输入 #1
3 2

样例输出 #1
16


#include<algorithm>
#include<iostream>
#include<cstring>
#include<cstdio>
#include<cctype>
#define ll long long
#define gc getchar
#define maxn 10
#define maxm 105     //由于可行状态占比极小，所以行内的可行状态不到100
using namespace std;


int get(int x){     //求当前状态中1的数量
    int sum=0;
    while(x){
        ++sum;
        x&=x-1;    //初赛考了，你做对了吗
    }
    return sum;
}

int n,m,N,tot,s[maxm],w[maxm];    //s[i]表示第i种可行状态的具体摆放，w[i]表示第i种状态棋子的个数
ll ans,f[maxn][maxm][maxm];    //ans最终用来统计答案,f[i][j][k]表示第i行第j种摆放方式
int main(){
    cin>>n;cin>>m;N=1<<n;
    for(int i=0;i<N;++i){
        if(i&i<<1)continue;  //如果非零说明有相邻棋子，则不合法
        s[++tot]=i;
        w[tot]=get(i);
        f[1][tot][w[tot]]=1;    //第一行需要单独初始化
    }
    for(int i=2;i<=n;i++){
        for(int j=1;j<=tot;j++){
            for(int k=1;k<=tot;k++){
                if(s[j]&s[k]) continue;//三种与上一行有冲突的情况
                if(s[j]&s[k]<<1) continue;
                if(s[j]&s[k]>>1) continue;
                for(int l=w[j];l<=m;l++){
                    f[i][j][l]+=f[i-1][k][l-w[j]];
                }
            }
        }
    }
    for(int i=1;i<=tot;i++) ans+=f[n][i][m];
    printf("%lld",ans);
    return 0;
}
数位DP
[2376. 统计特殊整数 - 力扣（LeetCode）](https://leetcode.cn/problems/count-special-integers/)
[数位 DP 通用模板，附题单（Python/Java/C++/Go） - 统计特殊整数 - 力扣（LeetCode）](https://leetcode.cn/problems/count-special-integers/solution/shu-wei-dp-mo-ban-by-endlesscheng-xtgx/)
将 n转换成字符串 s，定义 f(i,mask,isLimit,isNum) 表示构造从左往右第 i位及其之后数位的合法方案数，其余参数的含义为：
mask 表示前面选过的数字集合，换句话说，第 ii 位要选的数字不能在 mask 中。
isLimit 表示当前是否受到了 nn 的约束。若为真，则第 ii 位填入的数字至多为 s[i]，否则可以是 9。如果在受到约束的情况下填了 s[i]，那么后续填入的数字仍会受到 n 的约束。
isNum 表示 i前面的数位是否填了数字。若为假，则当前位可以跳过（不填数字），或者要填入的数字至少为 1；若为真，则必须填数字，且要填入的数字可以从 0 开始。
后面两个参数可适用于其它数位 DP 题目。
枚举要填入的数字，具体实现逻辑见代码。
下面代码中 Java/C++/Go 只需要记忆化 (i,mask) 这个状态，因为：
对于一个固定的 (i,mask)，这个状态受到isLimit 或 isNum 的约束在整个递归过程中至多会出现一次，没必要记忆化。
另外，如果只记忆化(i,mask)，dp 数组的含义就变成在不受到约束时的合法方案数，所以要在 !isLimit && isNum 成立时才去记忆化。

class Solution {
public:
    int countSpecialNumbers(int n) {
        string s=to_string(n);
        int m=s.size();
        vector<vector<int>> dp(m,vector<int>(1024,-1));
        function<int(int,int,bool,bool)> f=[&](int i,int mask,bool isLimit,bool isNum) -> int{
            if(i==m) return isNum;
            if(!isLimit&&isNum&&dp[i][mask]>=0) return dp[i][mask];
            int res=0;
            if(!isNum) res=f(i+1,mask,false,false);
            for(int d=1-isNum,up=isLimit?s[i]-'0':9;d<=up;d++){
                if((mask >> d&1)==0){
                    res+=f(i+1,mask|(1<<d),isLimit&&d==up,true);
                }
            }
            if(!isLimit&&isNum) dp[i][mask]=res;
            return res;
        };
        return f(0,0,true,false);
    }
};
[902. 最大为 N 的数字组合 - 力扣（LeetCode）](https://leetcode.cn/problems/numbers-at-most-n-given-digit-set/)

区间DP
通常区间 DP 问题都是，常见的基本流程为：
1.从小到大枚举区间大小len
2.枚举区间左端点 l ，同时根据区间大小 len 和左端点计算出区间右端点 r=l+len-1;
3.通过状态转移方程求 f[l][r] 的值
因此，我们 定义 f[l][r]  为考虑区间 [l,r] 的最长回文子序列长度为多少。
不失一般性的考虑  该如何转移。
由于我们的状态定义 没有限制 回文串中必须要选s[l]  或者s[r] 。
我们对边界字符s[l]  和s[r]  分情况讨论，最终的f[l][r]  应该在如下几种方案中取max ：
- 形成的回文串一定不包含s[l]  和 s[r]，即完全不考虑 s[l]  和 s[r] ：f[l][r]=f[l+1][r-1];
- 形成的回文串可能包含s[l] ，但一定不包含 s[r] ：f[l][r]=f[l][r-1];
- 形成的回文串可能包含s[l]，但一定不包含 s[r] ：f[l][r]=f[l-1][r];
- 形成的回文串可能包含s[l]，也可能包含 s[r] ，根据 s[l] 和 s[r]是否相等：f[l][r] = Math.max(f[l][r], f[l + 1][r - 1] + (s[l] == s[r] ? 2 : 0));
需要说明的是，上述几种情况可以确保我们做到「不漏」，但不能确保「不重」，对于求最值问题，我们只需要确保「不漏」即可，某些状态重复参与比较，不会影响结果的正确性。
class Solution {
    public int longestPalindromeSubseq(String s) {
        int n = s.length();
        char[] cs = s.toCharArray();
        int[][] f = new int[n][n]; 
        for (int len = 1; len <= n; len++) {
            for (int l = 0; l + len - 1 < n; l++) {
                int r = l + len - 1;
                if (len == 1) {
                    f[l][r] = 1;
                } else if (len == 2) {
                    f[l][r] = cs[l] == cs[r] ? 2 : 1;
                } else {
                    f[l][r] = Math.max(f[l + 1][r], f[l][r - 1]);
                    f[l][r] = Math.max(f[l][r], f[l + 1][r - 1] + (cs[l] == cs[r] ? 2 : 0));
                }
            }
        }
        return f[0][n - 1];
    }
}

序列DP
这里简单说下「线性 DP」和「序列 DP」的区别。
线性 DP 通常强调「状态转移所依赖的前驱状态」是由给定数组所提供的，即拓扑序是由原数组直接给出。更大白话来说就是通常有f[i][...]  依赖于f[i-1][...] 。
这就限定了线性 DP 的复杂度是简单由「状态数量（或者说是维度数）」所决定。
序列 DP 通常需要结合题意来寻找前驱状态，即需要自身寻找拓扑序关系（例如本题，需要自己通过枚举的方式来找左端点，从而找到可转移的前驱状态f[j-1] ）。
这就限定了序列 DP 的复杂度是由「状态数 + 找前驱」的复杂度所共同决定。也直接导致了序列 DP 有很多玩法，往往能够结合其他知识点出题，来优化找前驱这一操作，通常是利用某些性质，或是利用数据结构进行优化。
139.单词拆分
class Solution {
    public boolean wordBreak(String s, List<String> wordDict) {
        Set<String> set = new HashSet<>();
        for (String word : wordDict) set.add(word);
        int n = s.length();
        boolean[] f = new boolean[n + 10];
        f[0] = true;
        for (int i = 1; i <= n; i++) {
            for (int j = 1; j <= i && !f[i]; j++) {
                String sub = s.substring(j - 1, i);
                if (set.contains(sub)) f[i] = f[j - 1]; 
            }
        }
        return f[n];
    }
}
***

