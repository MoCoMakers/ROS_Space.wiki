The by writing a simple database query each member will be able to automatically assemble and run the version of code they want to run in a particular simulation run. It will automate the running the various shell scripts to make workspaces, packages, compile, build make, install, etc.

`CREATE TABLE node_topic (workspace TEXT, pacakage TEXT, node TEXT, topic TEXT, publish_subscribe TEXT);`

`CREATE TABLE nodes (workspace TEXT, package TEXT, node TEXT, language TEXT);`

`CREATE TABLE package (license TEXT, maintainer_email TEXT, maintainer TEXT, buildtool TEXT, pkg_name TEXT, path TEXT, description TEXT);`

`CREATE TABLE pkg_contents (pkg_name TEXT, content_type TEXT, name TEXT);`

`CREATE TABLE sub_depend (depend TEXT, sub_depend TEXT);`

`CREATE TABLE topics (topic TEXT, message TEXT);`

`CREATE TABLE workspace (ws_name TEXT, ws_path TEXT);`

`CREATE TABLE ws_contents (ws_name TEXT, pkg_name TEXT);`