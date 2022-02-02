- [Aliases](#aliases)
- [Callbacks](#callbacks)
- [Shell completion files](#shell-completion-files)
- [Scripting](#scripting)
    * [JSON support](#json-support)
    * [Interactive fuzzy-finder](#interactive-fuzzy-finder)
- [Logs](#logs)

## Aliases

To get basic aliasing, simply put a `pueue_aliases.yml` besides your `pueue.yml`.
Its contents should look something like this:

```yaml
ls: 'ls -ahl'
rsync: 'rsync --recursive --partial --perms --progress'
```

When adding a command to pueue, the **first** word will then be checked for the alias.
This means, that for instance `ls ~/ && ls /` will result in `ls -ahl ~/ && ls /`.\
If you want multiple aliases in a single task, it's probably best to either create a task for each command or to write a custom script.

## Callbacks

You can specify a callback that will be called every time a task finishes.
The callback can be parameterized in the `pueue.yml` file in the `daemon` section with some variables.

These are the available variables that can be used to create a command:

- `{{ id }}`
- `{{ command }}`
- `{{ path }}`
- `{{ result }}` (Success, Killed, etc.)
- `{{ exit_code }}` The shell exit code (0-255, can be `None` for killed/unspawned processes)
- `{{ group }}`
- `{{ output }}` The last few lines of process output. 10 by default, configurable in `pueue.yml`
- `{{ start }}` (times are UNIX timestamps or empty)
- `{{ end }}`
- `{{ enqueue }}`

Example callback:

```yaml
callback: "notify-send \"Task {{ id }}\nCommand: {{ command }}\nPath: {{ path }}\nFinished with status '{{ result }}'\nTook: $(bc <<< \"{{end}} - {{start}}\") seconds\""
```

Here's another example for macOS notifications:

```yaml
callback: "osascript -e 'display notification \"Finished with status {{ result }}\" with title \"Pueue task {{ id }}\" subtitle \"{{ command }}\"'"
```

Depending on how complex your callback becomes it might make sense to put into an external file:

```yaml
callback: '/path/to/callback "{{id}}" "{{command}}" "{{path}}" "{{result}}" "{{group}}" "{{start}}" "{{end}}" "{{enqueue}}"'
```

Make sure to restart the daemon after you make changes to `pueue.yml`.

## Shell completion files

Shell completion files can be created on the fly with `pueue completions $shell $directory`.
There's also a `build_completions.sh` script, which creates all completion files in the `utils/completions` directory.

Here's an example of where those files should be placed in Arch-Linux:

- Zsh: `/usr/share/zsh/site-functions/_pueue`
- Bash: `/usr/share/bash-completion/completions/pueue.bash`
- Fish: `/usr/share/fish/completions/pueue.fish`

The paths might differ for your Linux distribution, so please double-check those paths.

## Scripting

When calling pueue commands in a script, you might need to sleep for a short amount of time for now.
The pueue server processes requests asynchronously, whilst the TaskManager runs it's own update loop with a small sleep.
(The TaskManager handles everything related to starting, stopping and communicating with processes.)

A sleep in scripts will probably become irrelevant, as soon as this bug in rust-lang is fixed: [issue](https://github.com/rust-lang/rust/issues/39364)

### JSON Support

The Pueue client `status` and `log` commands support JSON output with the `-j` flag.
This can also be used to easily incorporate it into window manager bars, such as i3bar.

#### Filtering `pueue status`

It's possible to filter the `pueue status` output by filtering the json output with external tools and piping it back into `pueue format-status`

The most simple example would be something like this:

```sh
pueue status --json | jq -c '.tasks' | pueue format-status
```

### Interactive fuzzy-finder

![2021-04-23T00:16:44,711151768+01:00](https://user-images.githubusercontent.com/18732253/115796237-0900e000-a3c1-11eb-8dd5-36f6adf2017b.png)

These scripts provide interactivity, fuzzy-finding and live-logging facilities to `pueue` using [`jq`](https://github.com/stedolan/jq), [`skim`](https://github.com/lotabout/skim) and `tr` (from [GNU coreutils](https://www.gnu.org/software/coreutils/)). It's assumed that these dependencies are installed, and that a POSIX shell is being used (`dash`, `bash`, `zsh`, etc.).

To install, save the following functions in a script sourced by your shell, such as `~/.profile`, `~/.bash_profile`, `~/.login`, etc.:

```shell
format_lines() {
	lines="${1}" ;
	delimiter="${2}" ;
	formatter="${3}" ;
	line_count="$(printf "%s\n" "${lines}" | wc -l)" ;
	counter=1 ;
	accumulator="" ;
	printf "%s\n" "${lines}" | while read -r line ; do
		accumulator="${accumulator:+${accumulator}${delimiter}}$($formatter "${line}")" ;
		if test "${counter}" -eq "${line_count}" ; then
			printf "%s" "${accumulator}" ;
		else
			counter=$((counter + 1)) ;
		fi ;
	done ;
}

identity() {
	printf "%s" "${1}" ;
}

pw() {
	format_ids() {
		printf "%s" "${1%%,*}" ;
	}

	print_ids() {
		format_lines "${1}" " " format_ids ;
	}

	format_jq_properties_output() {
		printf "'\\(.%s)'" "${1}" ;
	}

	generate_jq_properties_output() {
		format_lines "${1}" "," format_jq_properties_output ;
	}

	generate_header() {
		printf "(id,%s)" "$(format_lines "${1}" "," identity)" ;
	}

	offer_options() {
		tasks="${1}" ;
		extra_properties="${2}" ;
		header="Select processes $(generate_header "${extra_properties}"):
" ;
		if ! test -z "${3+x}" ; then
			shift ;
			shift ;
			command="Command: pueue ${*}
" ;
			header="${command}${header}" ;
		fi ;
		# `\(.id)` has to be first and is expected by `format_ids()` and `pueue_log` to be preceded by a comma.
		printf "%s" "${tasks}" | jq -r ".[] | \"\(.id),$(generate_jq_properties_output "${extra_properties}")\"" | sk --header "${header}" -m --preview="pueue_log {}" ;
	}

	print_selected() {
		extra_properties="${1}" ;
		tasks="${2}" ;
		selected_ids="${3}" ;
		with_commas="$(printf "%s" "${selected_ids}" | tr ' ' ',')" ;
		printf "%s" "${tasks}" | jq -r ".[] | select(.id == (${with_commas})) | \"\(.id),$(generate_jq_properties_output "${extra_properties}")\"" ;
	}


	format_jq_properties_filter() {
		printf "%s: .%s" "${1}" "${1}" ;
	}

	# Edit this to add, remove or rearrange properties as desired.
	extra_properties="group
path
status
command
start" ;
	# `id: .id` has to be present.
	tasks="$(pueue status -j | jq -j "[.tasks | to_entries[] | [.value] | .[] | { id: .id, $(format_lines "${extra_properties}" ", " format_jq_properties_filter) }]")" ;
	if test "${#}" -eq 0 ; then
		selected_ids="$(print_ids "$(offer_options "${tasks}" "${extra_properties}")")" ;
		if ! test -z "${selected_ids}" ; then
			printf "Selections %s:\n%s\nInput subcommand and arguments: " "$(generate_header "${extra_properties}")" "$(print_selected "${extra_properties}" "${tasks}" "${selected_ids}")" ;
			read -r subcommand ;
			# Unquoted `${subcommand}` and `${selected_ids}` on purpose to cause word splitting.
			pueue ${subcommand} ${selected_ids} ;
		fi ;
	else
		selected_ids="$(print_ids "$(offer_options "${tasks}" "${extra_properties}" "${@}")")" ;
		if ! test -z "${selected_ids}" ; then
			# Unquoted `${selected_ids}` on purpose to cause word splitting.
			pueue "${@}" ${selected_ids} ;
		fi ;
	fi ;
}

pr() {
	pw restart -ik ;
}

pk() {
	pw kill ;
}

```

Then save the following script somewhere in your `$PATH` as `pueue_log` and set the executable bit for it (e.g., if it's saved as `~/.local/bin/pueue_log`, run `chmod +x ~/.local/bin/pueue_log`):

```shell
#!/bin/sh
# This expects the character after `\(.id)` in `offer_options()` to be a comma.
pueue log "${1%%,*}" ;
```

After restarting your shell, you can then invoke the `pw`, `pr` or `pk` functions to activate the interactive fuzzy-finder. Navigation is done with the <kbd>↑</kbd> and <kbd>↓</kbd> arrow keys, selection toggling with <kbd>Tab ↹</kbd>, and selection confirmation with <kbd>↵ Return</kbd>.

## Logs

All logs can be found in `${pueue_directory}/logs`.
Logs of previous Pueue sessions will be created whenever you issue a `reset` or `clean`.
In case the daemon fails or something goes wrong, the daemon will print to `stdout`/`stderr`.
If the daemon crashes or something goes wrong, please set the debug level to `-vvvv` and create an issue with the log!

If you want to dig right into it, you can compile and run it yourself with a debug build.
This would help me a lot!
