# Getting Started with Henry

## Installation
The source code is currently hosted on GitHub at https://github.com/josephaxisa/henry/henry. The latest released version can be found on [PyPI](https://pypi.org/project/henry/) and can be installed using:

    $ pip install henry

### Updating Henry
When there is a new version of Henry available, the installed version should first be uninstalled and then installed again using the above pip command. Using `pip install henry --upgrade` is **NOT** recommended as it also updates all dependencies, which can cause a lot of problems if you are working on other projects.

Once installation is complete, it can be verified by running:

    $ henry help

which should output:
```
usage: henry command subcommand [subcommand options] [global options]

                                  ./#&@@@@@@@@&@@@@#/,
                               /%&@@#,,****,,.*@@  ((/(
                            ,&@@@@&%/*,,,,,*/(#%&&%%%
                          /&%...,,,***/////(##%&&&&@@@@@%#
                         *%  ....,,**//((#%%&&&@@@@@@@@@&%#
                         (&@@@@@@@@@@@@@@@@@@@@@@@@@@@@&&&%.
                         #&@@&@@#%@@@&@@@@@@@@@@@@@@@@@&&&%
                        .#@@@%@@/%*/(@,@/@#*@@@@@@@@@@@&&&%.
                        ,#@@@@@@@@@@@@%#(%*@@@@@@@@@@@@&&&%.
                       ,(#&&@@@@@&&&&&&&&&&&&&&%%%%%%%%%%%&%#
                       ,(#&&@@@@@@@&&&&&&&&&&&&&&&&%%%&&%%&%#
                         (##&@########%%%%%%%%%%%%%%%%%%%%#
                         /(#,@@&(((((((((% @@@&(((((((((((/
                         *(#.@@@(/#%#(/((  &@@@(((((((((((*
                         *((%..%&@@@@@%((%    %(((((((((((* .
                         ,((((((&@@@@@@(/(((((((((((((((((*%/*
                         ,(((##((&@@@@(/(#@@(((((((((((((/((/*
                         ,((((((%((((((#@#(((((((((((((((/%//*
                          */((((((#&&%(((((((((((((((((((/&//*
                           *&@@@@@########%&@#&@&%%###(/#&/.
                        ...%&&@&%%.........@@&@@%,.,..,/#@@@(
                          .*%&&@&*.........%&%%%#...

Available Commands:
pulse                                      Runs diagnostic tests to check the overall 
                                           health of your Looker instance
analyze [projects | models | explores]     Analyses projects, models and explores to help 
                                           identify model bloat
vacuum  [models | explores]                Identifies and outputs a list of unused content 
                                           in models and explores

Global Options:
  --host host                              Looker host in the form of hostname.looker.com
  --port port                              The port for API requests (default: 19999)
  --client_id client_id                    API3 client_id
  --client_secret client_secret            API3 client_secret
  --path path                              Specify config file path. Defaults to the
                                           user's current working directory.
  --output path                            Save output to file
  --alias alias                            Store auth credentials in config file under specified alias

  --persist                                Remember the auth access token for subsequent API calls
  --plain                                  Suppress table headers and format lines
  -q, --quiet                              Silence output
  -h, --help

Run `henry <command> <subcommand> --help` for help with a specific command.
```

### Credentials
Store login information by creating the file `config.yml` with the API3 credentials in the directory where the script is being run. Otherwise, you can specify the path to the config file using the `--path` option.

```
hosts:
  host_alias:
    access_token: ''
    host: foo.bar.companyname.com
    id: AbCdEfGhIjKlMnOp
    secret: QrStUvWxYz1234567890
```

Make sure that the `config.yml` file has restricted permissions by running `chmod 600 config.yml`. The tool will refuse to use the config file if this is not the case and it also ensures that the permissions are correct every time it writes to the file.

If the tool is run without passing a host, for example with:

    $ henry analyze models

then Henry will look for default alias in the config file called `looker`, as if it were run using:

    $ henry analyze models --host=looker

The API3 credentials can also be passed through the command line with `--client-id` and `--client-secret`. The supplied API3 credentials can also be stored in the `config.yml` file using the `--store` flag.

## Host and Port
If a `config.yml` file is being used for the credentials, the host is read from there. Otherwise, this can be passed to Henry in the form of `yourhostname.looker.com` using the `--host` option. 

The Looker API is usually available at port 19999. If this is the case then you do not need to specify a port. Otherwise, you will need to pass the port using the `--port` option.