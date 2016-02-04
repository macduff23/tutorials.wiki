## Guide to Building Tutorials

This guide will explain how we will convert all of our tutorials in our repo into editor friendly HTML which we ensures that our tutorials will have at least similar format (depending on CSS) across the web.

### Pre-Requisites

- Ruby Installed
- Jekyll Installed

You'll need to have `ruby` and `gem` installed on your machine to build the tutorials. Once ruby is installed you can run

```
gem install jekyll
```

to install Jekyll.

### Steps

To convert all of the tutorials in the repo you'll simply need to traverse into the `util` directory using `cd`

Next to build all of the tutorials there is a convenient `build_tutorials.sh` script that will do all of the heavy lifting. Simply run this bash script and it will convert all of the markdown tutorials into html format. You can find all of the newly converted tutorials under `util/build/_site/tutorials`

Easy copy-paste script to build tutorials (assuming your terminal is already pointing at the repo directory).

```
cd ./util
bash build_tutorials.sh
cd build/_site/tutorials
```

From here you can simply open and copy the HTML to use wherever you want.

