🐸

#### Way 1
```sh
git clone --recurse-submodules https://github.com/iut-swe-dumps/swe24
```

or

#### Way 2
```sh
git clone https://github.com/iut-swe-dumps/swe24
cd swe24
git submodule update --init --recursive
```

both are equivalent