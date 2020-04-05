描述：

tableView的tableHeaderView可以正常点击
向上滚动TableView，再向下滚动，直到返回顶部
tableHeaderView上的所有控件第一次无法点击，第二次就好了
原因：因为需要限制顶部的滚动区域，所以做了如下操作

```C++
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    if (scrollView.contentOffset.y < 0) {
        [scrollView setContentOffset:CGPointZero];
    }
}
```
解决办法：
```C++
- (void)scrollViewDidScroll:(UIScrollView *)scrollView {
    if (scrollView.contentOffset.y < 0) {
        id<UIScrollViewDelegate> deleagte = scrollView.delegate;
        scrollView.delegate = nil;
        [scrollView setContentOffset:CGPointZero];
        scrollView.delegate = deleagte;
    }
}
```