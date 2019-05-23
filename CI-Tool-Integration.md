# Overview
The purpose of this page is for users to provide examples on how they've integrated VUnit with CI tools.

# Travis
An example of [Travis](https://travis-ci.org) integration can be found [here](https://github.com/VUnit/vunit/blob/master/.travis.yml)

# Appveyor
An example of [Appveyor](https://www.appveyor.com/) integration can be found [here](https://github.com/VUnit/vunit/blob/master/.appveyor.yml)

# Gitlab

Here is an example of a .yml file for [Gitlab](https://gitlab.com) integration

``` yml
image: debian:stretch
build:
  stage: build
  before_script:
    - apt-get update
    - apt-get install -y curl gnat python3 python3-pip
    - mkdir ghdl
    - curl -L https://github.com/ghdl/ghdl/releases/download/20181129/ghdl-20181129-stretch-mcode.tgz | tar xz -C ghdl
    - pip3 install vunit-hdl
  script:
    - export PATH=$PATH:./ghdl/bin
    - export VUNIT_SIMULATOR=ghdl
    - python3 ./run.py -x ./report.xml
  artifacts:
    reports:
      junit: ./report.xml
    paths:
      - ./report.xml
```