# Operating System Identification

`os_release` module implements the /etc/os-release file parser per freedesktop.org standard.
Learn more at [os-release(5)](https://www.freedesktop.org/software/systemd/man/latest/os-release.html).

Usage example:

```v
import os_release

fn main() {
	release_data := os_release.os_release()
	os_name := release_data['NAME'] or { 'Linux' }
	os_id := release_data['ID'] or { 'linux' }
	println('OS Name: ${os_name}')
	println('OS ID: ${os_id}')
}
```
