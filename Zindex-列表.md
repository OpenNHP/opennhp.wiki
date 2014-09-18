@global-z-index: 1000;

@z-index-navbar:            @global-z-index + 20; // THIS IS WIDGET

@z-index-dropdown:          @global-z-index;
@z-index-popover:           @global-z-index + 10;
@z-index-tooltip:           @global-z-index + 30;
@z-index-navbar-fixed:      @global-z-index + 30;
@z-index-modal-background:  @global-z-index + 40;
@z-index-modal:             @global-z-index + 50;
@z-index-paragraph:         @global-z-index + 60;  // THIS IS WIDGET
@z-index-figure:            @global-z-index + 60;
@z-index-sticky:            @global-z-index + 19;
@z-index-mainnav:           @global-z-index + 30;

@z-index-dimmer:            @global-z-index + 20;

@offcanvas-z-index:         (@global-z-index + 30);

## CSS

## JS 插件

## Web 组件

<table>
<thead><th>名称</th><th>class</th><th>z-index 值</th><th>变量</th><th>方式</th></thead>
<tbody>
<tr>
  <td>gotop</td><td><code>.am-gotop-fixed</code></td><td> 1010 </td><td> -- </td><td> position: fixed </td>
</tr>
<tr>
  <td>figure</td><td><code>.am-figure-wrap</code></td><td> 1060 </td><td>@z-index-figure</td><td> position: fixed </td>
</tr>
<tr>
  <td>menu.default</td><td><code>.am-menu-sub</code></td><td> 1000 </td><td>@z-index-dropdown</td><td> position: absolute </td>
</tr>
<tr>
  <td>menu.dropdown1</td><td><code>.am-menu-nav</code></td><td> 1000 </td><td>@z-index-dropdown</td><td> position: absolute </td>
</tr>
<tr>
  <td>menu.dropdown2</td><td><code>.am-menu-nav</code></td><td> 1000 </td><td>@z-index-dropdown</td><td> position: absolute </td>
</tr>
<tr>
  <td>menu.one</td><td><code>.am-menu-nav-sub-wrap</code></td><td> 1000 </td><td>@z-index-dropdown</td><td> position: relative </td>
</tr>
<tr>
  <td>menu.slide1</td><td><code>.am-menu-sub</code></td><td> 1000 </td><td>@z-index-dropdown</td><td> position: relative </td>
</tr>
<tr>
  <td>menu.slide2</td><td><code>.am-menu-sub</code></td><td> 1999 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
  <td rowspan=3>navbar</td><td><code>.am-navbar</code></td><td> 1020 </td><td> @z-index-navbar </td><td> position: fixed </td>
</tr>
<tr>
  <td><code>.am-navbar-nav</code></td><td> 1025 </td><td> @z-index-navbar + 5 </td><td> position: relative </td>
</tr>
<tr>
  <td><code>.am-navbar-actions</code></td><td> 1019 </td><td> @z-index-navbar - 1 </td><td> position: absolute </td>
</tr>
<tr>
  <td rowspan=2>paragraph</td><td><code>.am-paragraph-wrap</code></td><td> 1060 </td><td> @z-index-paragraph </td><td> position: fixed </td>
</tr>
<tr>
  <td><code>.am-paragraph-wrap header</code></td><td> 1061 </td><td> @z-index-paragraph + 1 </td><td> position: absolute </td>
</tr>
<tr>
  <td>slider.b1/.b2/.b3/.c3/.c4/.d1/.default/.one</td><td><code>.am-direction-nav a</code></td><td> 10 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
  <td>tabs.d2</td><td><code>.am-tabs-nav::after</code></td><td> 1 </td><td> -- </td><td> position: absolute </td>
</tr>
</tbody>
</table>