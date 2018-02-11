# 常用小技巧

## ParseServer配置注意事项
1. serverUrl要为实际访问的地址或者域名
    > 如.env中的ORIGIN，如果是包含域名的签名，则一定要配置为该域名
1. serverUrl的配置应该要放在appId和masterKey的后面，否则或提示未授权 

## 创建（更新)对象  

- 常规方法
``` javascript
const person = new Parse.Object("Person");
//person.id = "123kk342424";//取消注释则为更新
person.set("name","zhang");
person.set("age",40);
await person.save();
```

- JSON数据
``` javascript 
const person =  new Parse.Object("Person");
//person.id = "123kk342424";//取消注释则为更新
await person.save({name:"zhang",age:40});
```

- 混合方式
```javascript
let user = new Parse.User();
const newUser = await user._linkWith("wechat", {
  authData: { access_token, id: openid }
});

if (!newUser.get("openId")) {
  newUser.set("openId", openid);
  let info = null;
  try {
    const { userInfo } = await wepy.getUserInfo();
    info = userInfo;
  } catch (error) {
    info = {
      nickName: "别样小清新",
      gender: 0,
      city: "朝阳",
      province: "北京",
      country: "中国",
      avatarUrl: "https://cjsq.xyz:13388/imgs/other/03.jpg",
      language: "zh_CN"
    };
  }
  await newUser.save(info);
}
```

- 混合方式二
```javascript
const bs = [
  {
    name: "7号楼小卖铺",
    cover: "https://cjsq.xyz:13388/imgs/750/1.jpg",
    postId: "J7oV6rYRAz",
    channelId: "zJxGnzpzxs",
    communityId: "813uPsfjPt"
  },
  {
    name: "北区食堂",
    cover: "https://cjsq.xyz:13388/imgs/750/2.jpg",
    postId: "IiJN1EVvSU",
    channelId: "Vmr3XfrbwJ",
    communityId: "813uPsfjPt"
  },
  {
    name: "顺达财务",
    cover: "https://cjsq.xyz:13388/imgs/750/3.jpg",
    postId: "ETsS4nRznL",
    channelId: "vJZHGam2Te",
    communityId: "fj4IzR4ZWB"
  }
];
const pos = bs.map((b, index) => {
  const { name, cover, postId, channelId, communityId } = b;
  const post = new Parse.Object("Post", { id: postId });
  const channel = new Parse.Object("Channel", { id: channelId });
  const community = new Parse.Object("Community", { id: communityId });
  const banner = {
    name,
    cover,
    post,
    channel,
    community,
    order: index,
    public: true,
    publicOrder: index
  };
  const bannerPO = new Parse.Object("Banner", banner);
  return bannerPO;
});
console.log(pos);
await Parse.Object.saveAll(pos);
```

## objectId
> 如果对象为ParseObject对象，则可以直接通过id访问
``` javascript
const obj = new Parse.Object('obj'); 
obj.id ='xxxxx'; //可关联到该对象；实现数据的更新或者删除

//也可以从查询的对象中通过parseObject.id获取objectId;
const query = new Parse.Query("Person");
const first = await query.first();
const id = first.id;
```

## 对象删除
``` javascript
const obj =  new Parse.Object('obj');
obj.id = 'xxxx';
await obj.destrory();
```

## relation查询
> 如果对象的属性为relation，可以通过equalTo也可以实现包含查询
``` javascript
const user = await Parse.User.currentAsync();
const roleQuery = new Parse.Query(Parse.Role);
roleQuery.equalTo('users', user);
const resultRoles = await roleQuery.find();
```

```javascript
// 1. create book parse object;
// let’s say we have a few objects representing Author objects
var authorOne = ...
var authorTwo = ...
var authorThree = ...

// now we create a book object
var book = new Parse.Object("Book");

// now let’s associate the authors with the book
// remember, we created a "authors" relation on Book
var relation = book.relation("authors");
relation.add(authorOne);
relation.add(authorTwo);
relation.add(authorThree);

// now save the book object
book.save();

// 2. relation query
// create a relation based on the authors key
var relation = book.relation("authors");

// generate a query based on that relation
var query = relation.query();

// now execute the query and will the authors

// 3. equalTo on relation
// suppose we have a author object, for which we want to get all books
var author = ...

// first we will create a query on the Book object
var query = new Parse.Query("Book");

// now we will query the authors relation to see if the author object we have
// is contained therein
query.equalTo("authors", author);
```

## 多个对象操作
```javascript 
await Parse.Object.saveAll([ParseObject]);
await Parse.Object.destroyAll([ParseObject]);
```

## 多个条件查询
``` javascript
var lotsOfWins = new Parse.Query("Player");
lotsOfWins.greaterThan("wins", 150);

var fewWins = new Parse.Query("Player");
fewWins.lessThan("wins", 5);

var mainQuery = Parse.Query.or(lotsOfWins, fewWins);
const list = await mainQuery.find();
```

## 符合查询及变量变成属性
```javascript 
const isLeader = roles.indexOf('领导') > -1;
const taskQuery = new Parse.Query('Task');
taskQuery.notEqualTo('status', '已完成');
if (!isLeader)
    taskQuery.equalTo('worker', user);

const finishedTaskQuery = new Parse.Query('Task');
finishedTaskQuery.equalTo('status', '已完成');
if (!isLeader)
    finishedTaskQuery.equalTo('worker', user);
let theDate = moment().format('YYYY-MM-DD');
theDate = new Date(theDate);
finishedTaskQuery.greaterThan('endAt', theDate);

const query = Parse.Query.or(taskQuery, finishedTaskQuery);
query.select('kind', 'status');

const list = await taskQuery.find();

const kindArr = _.groupBy(list, t => t.get('kind'));
const tasksInfo = Object.keys(kindArr).map(kind => {
    const statusArr = _.groupBy(kindArr[kind], t => t.get('status'));
    const arr = Object.keys(statusArr).map(status => ({[status]: statusArr[status].length}));
    return {[kind]: arr};
});
```

## 查询关联对象，不但要include，还要select包含
```javascript 
const siQuery = new Parse.Query('ServiceInfo');
siQuery.equalTo('order', o);
siQuery.equalTo('fromUser', 0);
siQuery.include(['orderProduct']);
siQuery.select('isFix', 'orderProduct', 'serviceItem', 'price', 'userMemo');
```

## 关联查询
> 在ParseServer中，matchesQuery类似于SQL中的innerjoin查询,以下是查询所有包含文章包含图片的评论
```javascript 
var Post = Parse.Object.extend("Post");
var Comment = Parse.Object.extend("Comment");
var innerQuery = new Parse.Query(Post);
innerQuery.exists("image");
var query = new Parse.Query(Comment);
query.matchesQuery("post", innerQuery);
query.find({
  success: function(comments) {
    // comments now contains the comments for posts with images.
  }
});
```

## 从JSON返回
```javascript 
Parse.Object.fromJSON({...task, className: 'Task'});
```

## 不用include实现从引用对象中获取部分字段
```javascript 
const taskQuery = new Parse.Query('Task');
taskQuery.select('order.orderId', 'order.name', 'order.getKind', 'order.sendKind', 'order.productCount', 'order.expressNO');
const task = await taskQuery.get(taskId);
const order = task.get('order').toJSON();
```

## include数组对象
```javascript 
const taskQuery = new Parse.Query('Task');
taskQuery.include(['order.finishedTasks', 'subOrder.finishedTasks']);//不可少
taskQuery.select('order.finishedTasks', 'subOrder.finishedTasks', 'isSubOrder');
const task = await taskQuery.get(taskId);
const tasks = (task.get('isSubOrder') ? task.get('subOrder') : task.get('order')).get('finishedTasks');
const history = tasks.reverse().map(t => ({
    id: t.id,
    kind: t.get('kind'),
    endAt: t.get('endAt'),
    memo: t.get('memo'),
}));
return history;
```

## Parse.Query
```javascript 
query.find()，如果没查询到结果，则返回空数组[]；
query.get,query.first()，如果未找到，则返回undefined。
```
