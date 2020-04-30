At the moment Kodi 18.x Leia is the stable release and and the code after operations will always return to those defaults.

make is a utility for building and maintaining from source code. It's available on Unix-like operating systems.
This source includes a makefile so make can be used locally or on CI with the source.

Depending on the system you are on you need this installed to use all this command:

(If you get errors you might miss one of this dependency)

* libxml2-utils (on Ubuntu/Debian sudo apt -y install libxml2-utils)
* gettext (on Ubuntu/Debian sudo apt -y install gettext)
* python -m pip install --upgrade pip
* pip install -r requirements.txt
* pip install kodi-addon-checker

List of intended operations (most common):

`make			    # This will run all checks and create Zip for both Leia and Matrix`
`make test		    # Will run just test for Leia`
`make test-multi		    # Will run test for both Leia and Matrix`
`make test-light		    # Run just basic python sanity tests`
`make kodi-all		    # Will run Kodi add-on cheker for both Leia and Matrix`
`make kodi-leia		    # Will run Kodi add-on cheker for Leia`
`make kodi-matrix	    # Will run Kodi add-on cheker for Matrix`
`make zip		    # Will make zip for both Leia and Matrix`
`make zip-leia		    # Will make zip just for Leia`
`make zip-matrix		    # Will make zip just for Matrix`
`make git-zip		    # Will make zip from last commit`
`make abi-leia		    # Will edit addon.xml for Leia`
`make abi-matrix		    # Will edit addon.xml for Matrix`
`make test-language-sync		# Will check if language files are in sync`
`make test-language-maintained	# Will inform of status of translations`