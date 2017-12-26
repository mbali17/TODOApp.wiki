
1.Get the tar file.This is used to get the tar file via the command line.This can also be downloaded using graphical interface.
   
          **NOTE:: Make sure to download the appropriate jdk version for your platform.the**

wget --no-check-certificate -c --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u151-b12/e758a0de34e24606bca991d704f6dcbf/jdk-8u151-linux-x64.tar.gz

	To verify if the downloaded file is a tar file you can use tbe following command.
		file <name_of_downloaded_file>
2.untar using tar -zxvf <name_of_downloaded_file> .

3.update the atlternative using the follwoing command.
   
        sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/java/jdk1.7.0_65/bin/java" 1 	   
        sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/java/jdk1.7.0_65/bin/javac" 1 
        sudo update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/lib/java/jdk1.7.0_65/bin/javaws" 1

4.create a folder named "java" under /usr/lib -- while this folder can be created anywhere but,third party libraries are installed in /usr/lib
 
5.Add the following to the .bashrc file.

        export JAVA_HOME="/usr/lib/java/jdk1.8.0_151"
        export PATH="$JAVA_HOME/bin:$PATH"
