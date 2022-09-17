## Introduction

### Power-move
`sudo apt install dialog && ./dalek`

You can go through the configuration setup with our configuration generator! (Option 8)
![](https://i.ibb.co/RDffKzQ/Screenshot-from-2022-09-17-06-24-04.png)

If you don't want to do that, then you'll have to pay attention to what's next on this wiki page.

In order to get Dalek up and running for the first time, you'll need to make yourself a configuration file.
You can copy and paste the `conf/dalek.example.conf` to `conf/dalek.conf` or reuse one if you're updating.

### Style

The configuration file is a PHP file containing an array of information in $key => $value syntax. You will need to change these values to match your network.

Example:
```
$cf = [ // this is the global configuration array
  
  // an example key with an example value
  "example_key" => "example_value",

  // example of network name
  "network" => "MyChatNetwork",
]
```

### Main configuration keys and their values

`**` = Required

| Name | Expected value | Description |
|------|----------------|-------------|
| `network`** | `"yourNetworkName"` | The name of your network |
| `debugmode` | `"on"` or `"off"` | Whether or not you'd like to view debug information. You can also comment this out |
| `sid`** | "69L" | The three character server ID (must start with a number) | 
| `servicesname`** | `"services.example.org"` | The name your services ought to use when connecting to IRC |
| `uplink`** | IP or server name | Where to link to. Usually you will want to connect to `localhost`. When connecting to a remote host, you can connect with SSL/TLS by prefixing the IP or server name with `tls://` |
| `port`** | Port number | The port you have opened in your `unrealircd.conf` (in unrealircd) for servers to connect |
| `serverpassword`** | Password | The password to connect to IRC with |
| `contact_email`** | Email address | The email address you wish for people to see when banned from the server, should they need to contact you in case of error. |
| `sqlip`** | IP address of website | The IP of the website. If you are using CloudFlare or something similar, you will not be able to use the domain name. Can also be `localhost` |
| `sqluser`** | SQL Username | The username that was used when you created an SQL account for WordPress. |
| `sqlpass`** | SQL Password | The password for the username mentioned above. |
| `sqlsock` | Unix domain socket | Optionally you can use a Unix domain socket for SQL connections. |
| `logchan`** | `"#services"` | The name of the channel which Dalek should log to |
| `fail2ban` | `true` or `false` | Whether or not Dalek should issue an IP a server ban after a certain amount of failed authentication attempts. Can be commented out/empty. |
| `fail2ban-failcount` | Number/Integer | The amount of failed authentication attempts it takes to issue a ban. Must not be empty. |
| `fail2ban-bantime` | Number/Integer | The amount of minutes Dalek should ban a user for because of exceeding `fail2ban-failcount`. Must not be empty. |
| `autooper` | `"on"` or `"off"` | Whether or not to automatically grant Oper to connecting users who have access to Dalek.
| `cloak_users` | `true` or `"cloakmask"` | `"cloakmask"` lets you use placeholders for this configuration in your user account cloaks.<br>`%n` = Network name<br>`%a` = Account name<br>`%r` = Rank (staff/user/bot)

### WordPress configuration (in Dalek)

If you just went ahead with the default everything for WordPress like `wp_` as a prefix for your tables then you won't need to touch anything.
If you didn't use the default, then you'll need to grab your favourite editor again and head over to `src/modules/wordpress/wordpress.conf`.

### WordPress keys and their values
| Name | Expected value | Description |
|------|----------------|-------------|
| `dbprefix` | SQL Table prefix | This needs to match the prefix that you used for your tables when setting up WordPress. If you used the suggested default then you don't need to change this value. |
| `default_avatar` | URL | A link to the default avatar to be set on connecting users with IRCv3's `METADATA` if they don't have a profile picture. |


