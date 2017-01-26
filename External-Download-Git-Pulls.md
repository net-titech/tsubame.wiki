Interactive nodes on Tsubame are not connected to the internet. If you need to access to external files, you will need to access it through TokyoTech's proxy server or transfer the files via `scp` or `rsync` from a local network (inside TokyoTech or via VPN). Presently, only node `t2a006170` can connect to the proxy server.

**Proxy Server URL:** `proxy.noc.titech.ac.jp:3128`

# Initial Step

It is necessary to connect to node `t2a006170` before permitted to utilize TokyoTech's proxy server. Please refer [this](Accessing-Tsubame) guide if you are unsure how to access Tsubame.

1. First, we will need to login to Tsubame

    ```sh
    $ ssh your_id@login-t2.g.gsic.titech.ac.jp
    ```
    
    Replace `your_id` accordingly

2. Upon connecting, perform a second `ssh` to node `t2a006170`

    ```sh
    $ ssh t2a006170
    ```

3. You should be connected to `t2a006170` without requiring any username or password. Now, you can perform your downloads and submit the necessary jobs.

# Example 1: External File Download

This example describes the steps for downloading files externally. Change the url accordingly.

1. In node `t2a006170`, you can download an external file by appending the `http-proxy` argument as so, replacing `<file url>` with the respective file url:

    ```sh
    $ ssh wget <file url> -e use_proxy=on -e http_proxy=proxy.noc.titech.ac.jp:3128
    ```

    for instance,

    ```sh
    $ ssh wget http://speedtest.reliableservers.com/100MBtest.bin -e use_proxy=on -e http_proxy=proxy.noc.titech.ac.jp:3128
    ```
    
2. Alternatively, if you can express the mentioned arguments as environment variables as so:

    ```sh
    $ export http_proxy=proxy.noc.titech.ac.jp:3128
    ```

3. In case the request is of `https`, you can use `https_proxy` by `-e https_proxy` or exporting the environment variable.

    ```sh
    $ export https_proxy=proxy.noc.titech.ac.jp:3128
    ```

# Example 2: Git Clone/Pull

1. Git supports https proxy, and can be done if you would like to do a https pull/clone. You can do so by editing your .gitconfig file

    ```sh
    $ git config --global http.proxy proxy.noc.titech.ac.jp:3128
    ```

2. You can then perform a clone/pull

    ```sh
    $ git clone https://github.com/user/tsubame.git
    ```

   Note that the protocol has to be HTTP/HTTPS. It is possible to perform a ssh git pull (i.e git@github.com) if you are familiar with setting up a SOCKS5 proxy. Otherwise, the HTTP/HTTPS protocol is highly recommended.