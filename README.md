# VSG Rules

Shared configuration for the [VHDL Style Guide](https://github.com/jeremiah-c-leary/vhdl-style-guide)
(VSG). Use [`vsg.yml`](vsg.yml) to apply a consistent VHDL coding style across
projects, both locally and in CI.

## Usage

Install VSG and clone this repository:

```sh
python -m pip install 'vsg==3.36.0'
git clone https://github.com/VHDLivery/vsg-rules.git
```

Pass the configuration and one or more VHDL files to VSG:

```sh
vsg -c vsg-rules/vsg.yml -f path/to/design.vhd
```

Use the latest shared rules locally and in CI. In CI, check out the default
branch of this repository alongside your project and use the same command with
your project's source paths. Update the local rules checkout before running lint.

## Naming prefixes

The shared rules enforce `t_` for types, `st_` for subtypes, `v_` for variables,
`GC_` for generics, `C_` for constants, and `p_` for process labels.
Generic and constant identifiers use uppercase.
Check the use of `r_` versus `s_` and the role-specific AXI-Stream suffixes during
review.

## License

This configuration and its documentation are licensed under the
[MIT License](LICENSE). VSG is distributed separately under the
[GNU General Public License v3](https://github.com/jeremiah-c-leary/vhdl-style-guide/blob/master/LICENSE).