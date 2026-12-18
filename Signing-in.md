# Signing in

Click **Log in/out** on the EasyPDM tab (or **Log in** in the document panel).

1. SOLIDWORKS asks for the **server address**, for example `http://server:5000`. It is
   remembered for next time.
2. EasyPDM opens in your browser with a **code**. Sign in there if you are not signed in yet,
   check that the code is the one SOLIDWORKS shows, and click **Allow**. EasyPDM also shows the
   address of the computer that asked, in red when it is not the one you approve it on.
3. Click **OK** in SOLIDWORKS. It confirms who you are signed in as.

![EasyPDM in the browser asking to allow a CAD program, with the code it shows](images/device-login.png)

Your password never passes through SOLIDWORKS: it gets a token of its own, which you can see
and revoke under **Settings → Users** in EasyPDM. The login lasts a year and is shared by the add-in
and both macros.

While you are signed in, **Log in/out** is shown pressed, and the document panel's first line
says who is signed in and to which server. Clicking it again logs out.

You do not have to sign in first: when Upload or Download finds no valid login, it opens the
same sign-in in the browser before it starts. Only an EasyPDM server older than 0.9 has no
browser sign-in; there the macros ask for your login and password.
