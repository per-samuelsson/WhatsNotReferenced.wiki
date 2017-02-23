## Viewing tables and columns not referenced

Running without any parameters, its possible to see what tables and columns are not referenced:

`
star WhatsNotReferenced
`

Open a browser on default port and request `/WhatsNotReferenced`:

![/WhatsNotReferenced lookup](https://cloud.githubusercontent.com/assets/2902045/23254508/9d98226c-f9b8-11e6-814c-96373e2b637f.png)

## Dropping tables and columns not referenced

You can ask the app to drop those for you, by issuing

`
star WhatsNotReferenced please:drop
`

The app will display in the console what actions where carried out:

![Unreferenced assets as SQL statements](https://cloud.githubusercontent.com/assets/2902045/23254566/c3790532-f9b8-11e6-94ae-5ff3e121a3e7.png)

