# libcharls
This filter decodes JPEG-LS (ISO/IEC 14495-1) images using CharLS.

## JPEG-LS streams from a demultiplexer, and grey pictures

Besides whole `.jls` files, the filter takes a JPEG-LS stream
(`GF_4CC('j','l','s',' ')`, one picture per packet, a codec identifier GPAC
does not have), which is what the `dicom` filter sends. The properties of
the source are kept. When it declares the pixel format
`GF_4CC('G','R','1','6')` (16-bit grey, little endian), grey pictures leave
in that format with all their bits, for the `greywin` filter to window.

Since 1.0.10 a grey picture otherwise leaves as RGB, the grey replicated on
three channels: it used to leave as 8-bit greyscale, a format with no path
to the image writer, so grey `.jls` files did not display.

The module needs the full solver: it imports C++ runtime symbols that
`mm_solver_minimal` does not export. A stream that makes CharLS throw stops
the module rather than being refused.

## Requirements

[CMake](https://cmake.org/) is used as a build system. To install it, follow
[Debian build instructions](developing_in_debian.md).

[Emscripten SDK](https://emscripten.org/) is required for building
WebAssembly artifacts. To install it, follow the
[Download and Install](https://emscripten.org/docs/getting_started/downloads.html)
guide:

```bash
cd $OPT

# Get the emsdk repo.
git clone https://github.com/emscripten-core/emsdk.git

# Enter that directory.
cd emsdk

# Download and install the latest SDK tools.
./emsdk install latest

# Make the "latest" SDK "active" for the current user. (writes ~/.emscripten file)
./emsdk activate latest
```

## Building the accessor

```bash
# Setup EMSDK and other environment variables. In practice EMSDK is set to be
# $OPT/emsdk.
source $OPT/emsdk/emsdk_env.sh

# Assuming you are in the root level of the cloned repo :
emcmake cmake .
emmake make
```

Once built, you can use and distribute libcharls_1.wasm with your universal tags.

## Documentation

For more details, please visit our documentation at https://bevara.com/documentation/develop/.
