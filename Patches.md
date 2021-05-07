43 patches on top of upstream git v2.31.0:

* completion: zsh: add higher-priority location
* completion: bash: rename _get_comp_words_by_ref()
* completion: bash: trivial cleanup
* completion: bash: cleanup _get_comp_words_by_ref()
* completion: bash: refactor _get_comp_words_by_ref()
* completion: bash: simplify _get_comp_words_by_ref()
* completion: zsh: add correct removable suffix
* completion: zsh: add __gitcompadd helper
* completion: zsh: add elements individually in __gitcomp_opts
* completion: zsh: fix direct quoting
* completion: zsh: shuffle __gitcomp* functions
* completion: zsh: simplify __gitcomp_direct
* completion: bash: shuffle __gitcomp functions
* completion: bash: cleanup __gitcomp* invocations
* completion: add __gitcomp_opts
* completion: bash: improve __gitcomp description
* test: completion: add missing test
* completion: bash: simplify config_variable_name
* completion: improve __gitcomp suffix code
* completion: bash: change suffix check in __gitcomp
* completion: simplify __gitcomp
* completion: refactor __gitcomp
* completion: simplify equal suffix check
* completion: factor out check in __gitcomp
* completion: zsh: always set compset
* completion: zsh: add excluded options
* completion: zsh: fix extra space on foo=
* completion: zsh: add support for general -c opts
* completion: zsh: fix for undefined completions
* completion: zsh: add support for general -C opts
* completion: zsh: expand --git-dir file argument
* completion: zsh: fix options with arguments
* completion: bash: get rid of any non-append code
* completion: bash: get rid of _append() functions
* completion: bash: remove non-append functionality
* test: completion: add run_func() helper
* test: completion: switch __gitcomp_nl prefix test
* test: completion: fix currently typed words
* completion: bash: do not modify COMP_WORDBREAKS
* completion: bash: add correct suffix in variables
* completion: bash: fix for multiple dash commands
* completion: fix for suboptions with value
* completion: bash: fix prefix detection in branch.*

Last patch series sent: [20210426161458.49860-1-felipe.contreras@gmail.com](https://lore.kernel.org/git/20210426161458.49860-1-felipe.contreras@gmail.com/).