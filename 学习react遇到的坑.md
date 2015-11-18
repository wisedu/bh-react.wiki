**_react 版本0.14.2_**

从父组件传递数据和绑定数据
```javascript
//要显示的数据
var data = [
    {author: "Pete Hunt", text: "This is one comment", "otherKey":"test1"},
    {author: "Jordan Walke", text: "This is *another* comment", "otherKey":"test2"}
];

//一级组件
var CommentBox = React.createClass({
     componentDidMount: function() {
         //组件绑定数据
         this.setState({data: data});
    },
    render: function() {
        return (
            <div className="commentBox">
                <CommentList data={this.state.data} />
            </div>
        );
    }
});

//二级组件
var CommentList = React.createClass({
    render: function() {
        var commentNodes = this.props.data.map(function (comment, index) {
            return (
                //author={comment.author} 子组件通过this.props.author获取
                //text={comment.text} 子组件通过this.props.text获取
                //key字段必须保证其是唯一的
                <Comment author={comment.author} key={index} text={comment.text}>
                    //{comment.otherKey} 子组件通过this.props.children获取
                    {comment.otherKey}
                </Comment>
            );
        });
        return (
            <div className="commentList">
                {commentNodes}
            </div>
        );
    }
});
//三级组件
var Comment = React.createClass({
    render: function() {
        return (
            <div className="comment">
                <h2 className="commentAuthor">
                    //这里的this.props.author和下面的this.props.text需要在父组件中进行定义才能取到
                    {this.props.author}
                </h2>
                <span>{this.props.text}</span>
                //当父组件给了数据但是没有定义名称则只能用children获取
                <span>{this.props.children}</span>
            </div>
        );
    }
});

ReactDOM.render(
    <CommentBox data={data} />,
    document.getElementById('content')
);
```