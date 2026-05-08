<div id="toc" class="toc">
<div id="toctitle"><h2>Contents</h2></div>
<ul>
<li class="toclevel-1 tocsection-1"><a href="#Introducing_Gerrit"><span class="tocnumber">1</span> <span class="toctext">Introducing Gerrit</span></a></li>
<li class="toclevel-1 tocsection-2"><a href="#Registering_your_ssh_key_with_Gerrit"><span class="tocnumber">2</span> <span class="toctext">Registering your ssh key with Gerrit</span></a></li>
<li class="toclevel-1 tocsection-3"><a href="#Log_into_Gerrit"><span class="tocnumber">3</span> <span class="toctext">Log into Gerrit</span></a></li>
<li class="toclevel-1 tocsection-4"><a href="#Go_to_Settings"><span class="tocnumber">4</span> <span class="toctext">Go to Settings</span></a></li>
<li class="toclevel-1 tocsection-5"><a href="#Set_ssh_key"><span class="tocnumber">5</span> <span class="toctext">Set ssh key</span></a></li>
<li class="toclevel-1 tocsection-6"><a href="#Accessing_gerritfdio_from_within_DMZ_machine"><span class="tocnumber">6</span> <span class="toctext">Accessing gerrit.fd.io from within DMZ machine</span></a></li>
</ul>
</div>

<table class="page-title-banner" role="presentation">
  <tr>
    <td><a href="https://lf-networking.atlassian.net/wiki/spaces/FDio/overview?homepageId=908887007"><img src="fd.io-logo.png" alt="FD.io" height="96" /></a></td>
    <td><h1>VPP</h1></td>
  </tr>
</table>
<hr />
## Introducing Gerrit
[Gerrit](https://gerrit-review.googlesource.com/Documentation/) is the code review mechanism.
All code pushed is first verified and reviewed before it is merged.

## Registering your ssh key with Gerrit
In order to use ssh git urls for interacting with gerrit you will need to register your ssh public key with gerrit.

### Log into Gerrit
Go to [https://gerrit.fd.io](https://gerrit.fd.io)

You will see an screen like:

[![Gerrit Initial Screen](Images-Folder/570px-Gerrit_-_Initial.jpg)](Images-Folder/570px-Gerrit_-_Initial.jpg)

Click 'Login' in the upper right hand corner.

Sign in with your LF username and password:

[![Gerrit Login Screen](Images-Folder/570px-Gerrit_Code_Review_-_Sign_In.jpg)](Images-Folder/570px-Gerrit_Code_Review_-_Sign_In.jpg)

### Go to Settings
Click on your name in the upper right hand corner:

[![Gerrit Open Screen](Images-Folder/570px-Gerrit_-_Open.jpg)](Images-Folder/570px-Gerrit_-_Open.jpg)

Select 'Settings'

[![Gerrit Settings Screen](Images-Folder/570px-Gerrit_-_Settings jpg)](Images-Folder/570px-Gerrit_-_Settings jpg)

### Set ssh key
[Instructions for getting git and generating an ssh key on Windows](https://help.github.com/articles/generating-ssh-keys/#platform-windows)

When the 'Settings' screen comes up select 'SSH Settings' in the left hand nav (you can also use [this direct link](https://gerrit.fd.io/r/#/settings/ssh-keys)):

[![Gerrit Settings String Screen](Images-Folder/570px-Gerrit_-_Settings_String.jpg)](Images-Folder/570px-Gerrit_-_Settings_String.jpg)

Fill in your ssh public key (there are lots of helpful instructions on this screen for generating a key if you need it, and where to find your public key):

[![Gerrit Set_ssh_key Screen](Images-Folder/570px-Gerrit_-_Set_ssh_key jpg)](Images-Folder/570px-Gerrit_-_Set_ssh_key jpg)

Once you've filled it out it should look something like this:

[![Gerrit SSH_key_filled_in Screen](Images-Folder/570px-Gerrit_-_SSH_key_filled_in.jpg)](Images-Folder/570px-Gerrit_-_SSH_key_filled_in.jpg)

And once you've submitted it it should look something like this:

[![Gerrit SSH_key_-_complete Screen](Images-Folder/570px-Gerrit_-_SSH_key_-_complete.jpg)](Images-Folder/570px-Gerrit_-_SSH_key_-_complete.jpg)

### Accessing gerrit.fd.io from within DMZ machine
[Accessing public repo from within DMZ machine](https://wiki.fd.io/view/DEV/Chaining_Git_Over_SSH)
