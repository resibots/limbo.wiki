### Installing

Install `clang-format` package using your favorite package manager.

For e.g. in Ubuntu run: `sudo apt-get install clang-format-3.6`.

**Note that the script will either use** `clang-format` **executable (if found) or fallback to** `clang-format-3.6`

### Usage

On `limbo` root folder, run `./tools/clean_code.py src`. This will clean every file (recursively) in the src folder. If you wish to clean more folders you can run `python ./tools/clean_code.py folder1 folder2 ...`.

### Troubleshooting

Don't forget to set execute permissions to `tools/clean_code.py`. They should be there by default, but just in case.