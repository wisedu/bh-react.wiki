通过bind传递，不需要在ajax外定义一个变量
```javascript
componentDidMount: function() {
    $.ajax({
      url: this.props.url,
      dataType: 'json',
      cache: false,
      success: function(data) {
        this.setState({data: data});
      }.**bind(this),**
      error: function(xhr, status, err) {
        console.error(this.props.url, status, err.toString());
      }**.bind(this)**
    });
  },
```