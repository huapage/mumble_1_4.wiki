Refer to:
https://github.com/mumble-voip/mumble/blob/master/docs/dev/build-instructions/build_macos.md

Source code:
git clone https://github.com/mumble-voip/mumble.git mumble_1_4_287 --branch v1.4.287 --single-branch --recursive

Environment setting

set_env.sh, can put to home folder.

export LDFLAGS="-L/opt/homebrew/opt/qt@5/lib"

export CPPFLAGS="-I/opt/homebrew/opt/qt@5/include"

export PKG_CONFIG_PATH="/opt/homebrew/opt/qt@5/lib/pkgconfig"

export CMKAE_PREFIX_PATH="/opt/homebrew/opt/qt@5"

env | grep qt

run with

. ~/sen_env.sh

in build folder, run the following commands:

cmake .. -Dserver=OFF -Dice=OFF
( if you don't want to build server )

cmake --build .



bool SelfSignedCertificate::generate(CertificateType certificateType, QString clientCertName, QString clientCertEmail,
                                                                         QSslCertificate &qscCert, QSslKey &qskKey) {
 ...
        //if (CRYPTO_mem_ctrl(CRYPTO_MEM_CHECK_ON) == -1) {
        //      ok = false;
        //      goto out;
        //}

. ~/set_env.sh

Also need to add to path.

e.g.

PATH=/opt/homebrew/opt/qt@5/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:..

got an error said cannot find ice, can use the following way to solve:
cmake .. -Dserver=OFF -Dice=OFF

