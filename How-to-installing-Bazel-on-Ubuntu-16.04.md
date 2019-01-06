Step 1: **Install required packages**
* `sudo apt-get install pkg-config zip g++ zlib1g-dev unzip python`

Step2: **Download Bazel** (ex: `bazel-0.21.0-installer-linux-x86_64.sh`)

https://github.com/bazelbuild/bazel/releases

Step3: **Run the Bazel installer as follows**:

* `chmod a+x bazel-0.21.0-installer-linux-x86_64.sh`
* `./bazel-0.21.0-installer-linux-x86_64.sh --user`

Step4: **Set up your environment**
* `export PATH="$PATH:$HOME/bin"`

You can also add this command to your `~/.bashrc` file.
