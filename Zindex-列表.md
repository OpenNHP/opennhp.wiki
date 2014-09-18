## 全局设置
- @global-z-index: 1000;

<table>
<tbody>
<tr><td> @z-index-navbar </td><td> @global-z-index + 20 // THIS IS WIDGET </td></tr>
<tr><td> @z-index-dropdown </td><td> @global-z-index </td></tr>
<tr><td> @z-index-popover </td><td> @global-z-index + 10 </td></tr>
<tr><td> @z-index-tooltip </td><td> @global-z-index + 30 </td></tr>
<tr><td> @z-index-tooltip </td><td> @global-z-index + 30 </td></tr>
<tr><td> @z-index-navbar-fixed </td><td> @global-z-index + 30 </td></tr>
<tr><td> @z-index-modal-background </td><td> @global-z-index + 40 </td></tr>
<tr><td> @z-index-modal </td><td> @global-z-index + 50 </td></tr>
<tr><td> @z-index-paragraph </td><td> @global-z-index + 60  // THIS IS WIDGET </td></tr>
<tr><td> @z-index-figure </td><td> @global-z-index + 60 </td></tr>
<tr><td> @z-index-sticky </td><td> @global-z-index + 19 </td></tr>
<tr><td> @z-index-mainnav </td><td> @global-z-index + 30 </td></tr>
<tr><td> @z-index-dimmer </td><td> @global-z-index + 20 </td></tr>
<tr><td> @offcanvas-z-index </td><td> @global-z-index + 30 </td></tr>
</tbody>
</table>
      
## CSS
<table>
<thead><th>名称</th><th>class</th><th>z-index 值</th><th>变量</th><th>方式</th></thead>
<tr>
<td rowspan=2>button-group</td><td><code> .am-sticky.active </code></td><td> 2 </td><td> -- </td><td> position: relative </td>
</tr>
<tr>
<td><code> [data-am-button] > .am-btn > input[type="radio"] </code></td><td> -1 </td><td> -- </td><td> position: absolute </td>
</tr>

<tr>
<td rowspan=2>form</td><td><code> [class*='am-icon-'] </code></td><td> 2 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
<td><code> .am-form-set > input :focus </code></td><td> 2 </td><td> -- </td><td> position: relative </td>
</tr>

<tr>
<td rowspan=2>input-group</td><td><code> .am-form-field </code></td><td> 2 </td><td> -- </td><td> position: relative </td>
</tr>
<tr>
<td><code> .am-input-group-btn > .am-btn::active</code></td><td> 2 </td><td> -- </td><td> position: relative </td>
</tr>

<tr>
<td>pagination</td><td><code> .am-pagination > .am-active > span </code></td><td> 2 </td><td> -- </td><td> -- </td>
</tr>

<tr>
<td>utility</td><td><code>.am-angle::after</code></td><td> 1 </td><td> -- </td><td> position: absolute </td>
</tr>
</table>
## JS 插件

<table>
<thead><th>名称</th><th>class</th><th>z-index 值</th><th>变量</th><th>方式</th></thead>
<tbody>
<tr>
<td rowspan=2>ui.component</td><td><code>.am-sticky</code></td><td> 1019 </td><td> @z-index-sticky </td><td> position: fixed </td>
</tr>
<tr>
<td><code>.am-dimmer</code></td><td> 1020 </td><td> @z-index-dimmer </td><td> position: fixed </td>
</tr>
<tr>
<td>ui.dropdown</td><td><code>.am-dropdown-content</code></td><td> 1000 </td><td> @z-index-dropdown </td><td> position: absolute </td>
</tr>
<tr>
<td rowspan=5>ui.modal</td><td><code>.am-modal</code></td><td> 1100 </td><td> -- </td><td> position: fixed </td>
</tr>
<tr>
<td><code>.am-modal .am-modal-out</code></td><td> 1100 - 1 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-modal-actions</code></td><td> 1100 </td><td> -- </td><td> position: fixed </td>
</tr>
<tr>
<td><code>.am-modal-actions .am-modal-out</code></td><td> 1100 - 1 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-popup</code></td><td> 11000 </td><td> -- </td><td> position: fixed </td>
</tr>

<tr>
<td rowspan=2>ui.offcanvas</td><td><code>.am-offcanvas</code></td><td> 1030 </td><td> @offcanvas-z-index </td><td> position: fixed </td>
</tr>
<tr>
<td><code>.am-offcanvas-bar</code></td><td> 1030 + 1 </td><td> -- </td><td> position: fixed </td>
</tr>

<tr>
<td rowspan=3>ui.popover</td><td><code>.am-popup</code></td><td> 1900 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
<td><code>.am-popover-inner</code></td><td> 110 </td><td> -- </td><td> position: relative </td>
</tr>
<tr>
<td><code>.am-popover-caret</code></td><td> 100 </td><td> -- </td><td> position: absolute </td>
</tr>

<tr>
<td rowspan=2>ui.progress</td><td><code>.nprogress-bar</code></td><td> 1031 </td><td> -- </td><td> position: fixed </td>
</tr>
<tr>
<td><code>.nprogress-spinner</code></td><td> 1031 </td><td> -- </td><td> position: fixed </td>
</tr>

<tr>
<td rowspan=11>ui.pureview</td><td><code>.am-pureview</code></td><td> 1009 </td><td> -- </td><td> position: fixed </td>
</tr>
<tr>
<td><code>.am-pureview-slider li</code></td><td> 100 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
<td><code>.am-pureview-slider <br/>.am-pureview-slide-prev</code></td><td> 109 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-pureview-slider <br/>.am-pureview-slide-next</code></td><td> 109 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-pureview-slider <br/>.am-active</code></td><td> 110 </td><td> -- </td><td> position: relative</td>
</tr>
<tr>
<td><code>.pinch-zoom-container</code></td><td> 1101 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-pureview-direction</code></td><td> 1102 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
<td><code>.am-pureview-direction a</code></td><td> 1010 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-pureview-actions</code></td><td> 1010 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
<td><code>.am-pureview-bar,<br/>.am-pureview-actions</code></td><td> 1010 </td><td> -- </td><td> -- </td>
</tr>
<tr>
<td><code>.am-pureview-nav</code></td><td> 1011 </td><td> -- </td><td> position: absolute </td>
</tr>

<tr>
<td rowspan=3>ui.tabs</td><td><code>.am-tabs-bd</code></td><td> 1001 </td><td> -- </td><td> position: relative </td>
</tr>
<tr>
<td><code>.am-tab-panel</code></td><td> 999 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
<td><code>.am-tab-panel .am-active</code></td><td> 1000 </td><td> -- </td><td> position: relative </td>
</tr>
</tbody>
</table>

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
  <td>slider.b1/.b2/.b3/.c3<br/>/.c4/.d1/.default/.one</td><td><code>.am-direction-nav a</code></td><td> 10 </td><td> -- </td><td> position: absolute </td>
</tr>
<tr>
  <td>tabs.d2</td><td><code>.am-tabs-nav::after</code></td><td> 1 </td><td> -- </td><td> position: absolute </td>
</tr>
</tbody>
</table>