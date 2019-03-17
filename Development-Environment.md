To setup a development environment for open-contest:

1. Follow the instructions in the top-level README.md to install open-contest. Ensure that it runs successfully.
   I have used Ubuntu 18.04, and installed Docker following [these instructions](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04).
2. Clone the open-source project to (ex.) your home directory.
   ```
   cd ~
   git clone https://github.com/sschaub/open-contest
   ```
3. Make changes to code in ~/open-contest/src/main using your favorite Python editor.
4. To test changes, run the open-contest server as follows:
   ```
   bash ~/open-contest/test.sh
   ```
   
## Using Visual Studio Code

Visual Studio Code has a nice Python plugin. To get code completion in VS Code, follow these steps:

1. Create a soft link named `code` to the open-contest/src/main folder:
   ```
   ln -s ~/open-contest/src/main ~/code
   ```
2. Start VS Code with the PYTHONPATH environment variable pointing to the folder containing the code link, as follows:
   ```
   cd ~
   PYTHONPATH=~ code
   ```
3. Choose File > Open Folder and select the open-contest/src/main folder.
