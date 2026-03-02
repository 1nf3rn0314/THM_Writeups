# TryHackMe - Surfer (Easy)

**Description:** Surf some internal webpages to find the flag!

On visiting the website hosted, we see a login page.

![Login Page](images/login.png)

On trying the most commonly used credential which is `admin:admin`, we see a dashboard.

![Dashboard](images/dashboard.png)

On the **Recent Activity** pane, we find a clue as to where the flag is.

![Recent Activity](images/recent_act.png)

If we visit the page at `/internal/admin.php`, we see the page can only be accessed locally.

![Local Page](images/local.png)

There is an **Export to PDF** button at the end of the page. On clicking it, a PDF opens with the URL pointing to:
```
http://10.49.166.122/export2pdf.php
```

The PDF contains server details with the title:
```
Report generated for http://127.0.0.1/server-info.php
```

Also while checking the Export functionality, I kept the Network tab opened to see params getting passed on.

![Network Tab](images/network_tab.png)

What all this means is that, there is a php file `export2pdf.php` which takes in a `url` param, parses data and generates a PDF. From the PDF title, we see it accessed a local file hosted at server root namely `/server-info.php`. That means if we can modify the `url` param, we can access any local file and see its contents in the PDF that generates afterwards.

We can modify and resend requests in Firefox, so I will be using that.

1. Click on Headers tab.
2. Click Resend.
3. Scroll down to the bottom and modify the `url` param to this: `url=http%3A%2F%2F127.0.0.1%2Finternal%2Fadmin.php`. This is basically the URL-encoded version of the following: `url=http://127.0.0.1/internal/admin.php`
4. Click Send. We receive Base-64 encoded data.

Now to decode Base-64 encoded data, we will use the command line. Copy the encoded data first and open a new terminal and run the following commands.

```
$ echo -n '[base64 encoded data here]' | base64 -d > output
$ ls
output
$ file output
output: PDF document, version 1.7, 1 page(s)
$ mv output file.pdf
$ open file.pdf
```

Now you can see the flag.
```
flag{...}
```
---
