```bash
#!/bin/bash

function gitco {
  cd $1
  pwd
  git pull origin master
  cd -
}

gitco "polymer-elements"
gitco "polymer-ajax"
gitco "polymer-anchor-point"
gitco "polymer-animation"
gitco "polymer-collapse"
gitco "polymer-cookie"
gitco "polymer-file"
gitco "polymer-flex-layout"
gitco "polymer-google-jsapi"
gitco "polymer-grid-layout"
gitco "polymer-jsonp"
gitco "polymer-key-helper"
gitco "polymer-layout"
gitco "polymer-localstorage"
gitco "polymer-media-query"
gitco "polymer-meta"
gitco "polymer-mokc-data"
gitco "polymer-overlay"
gitco "polymer-page"
gitco "polymer-scrub"
gitco "polymer-selection"
gitco "polymer-selector"
gitco "polymer-shared"
gitco "polymer-signals"
gitco "polymer-view-source-link"

gitco "polymer-ui-elements"
gitco "polymer-ui-accordion"
gitco "polymer-ui-arrow"
gitco "polymer-ui-breadcrubs"
gitco "polymer-ui-card"
gitco "polymer-ui-collapsible"
gitco "polymer-ui-field"
gitco "polymer-ui-icon"
gitco "polymer-ui-icon-button"
gitco "polymer-ui-menu"
gitco "polymer-ui-menu-button"
gitco "polymer-ui-menu-item"
gitco "polymer-ui-nav-arrow"
gitco "polymer-ui-overlay"
gitco "polymer-ui-pages"
gitco "polymer-ui-ratings"
gitco "polymer-ui-scaffold"
gitco "polymer-ui-sidebar"
gitco "polymer-ui-sidebar-header"
gitco "polymer-ui-sidebar-menu"
gitco "polymer-ui-splitter"
gitco "polymer-ui-submenu-item"
gitco "polymer-ui-tabs"
gitco "polymer-ui-theme-aware"
gitco "polymer-ui-toggle-button"
gitco "polymer-ui-toolbar"
```