Clean before every build:
```bash
python3 waf distclean
```

After configuring:
```bash
python3 waf
python3 waf install
```

Configure for ARM64 iOS simulator:
```bash
export SDKROOT="$(xcrun --sdk iphonesimulator --show-sdk-path)"
export CXX="$(xcrun -sdk iphonesimulator -f clang++)" export CC="$(xcrun -sdk iphonesimulator -f clang)"  
export CXXFLAGS="-arch arm64 -target arm64-apple-ios13.0-simulator -isysroot $SDKROOT -std=c++17 -stdlib=libc++ -miphoneos-version-min=13.0 -Wno-undefined-var-template" CFLAGS="-arch arm64  -target arm64-apple-ios13.0-simulator -isysroot $SDKROOT -miphoneos-version-min=13.0"

python3 waf configure --cross-compile-ios-sim-arm --lightweight= --fft=ACCELERATE --build-static --prefix=build/essentia-ios-sim-arm --include-algos=FrameCutter,Windowing,Spectrum,MelBands,FFT,Magnitude,TriangularBands
```

Configure for x86_64 iOS simulator:
```bash
export SDKROOT="$(xcrun --sdk iphonesimulator --show-sdk-path)"
export CXX="$(xcrun -sdk iphonesimulator -f clang++)" export CC="$(xcrun -sdk iphonesimulator -f clang)"  
export CXXFLAGS="-arch x86_64 -isysroot $SDKROOT -std=c++17 -stdlib=libc++ -miphoneos-version-min=13.0 -Wno-undefined-var-template" CFLAGS="-arch x86_64 -isysroot $SDKROOT -miphoneos-version-min=13.0"

python3 waf configure --cross-compile-ios-sim --lightweight= --fft=ACCELERATE --build-static --prefix=build/essentia-ios-sim --include-algos=FrameCutter,Windowing,Spectrum,MelBands,FFT,Magnitude,TriangularBands
```

Configure for ARM64 iOS devices:
```bash
export SDKROOT="$(xcrun --sdk iphoneos --show-sdk-path)"
export CXX="$(xcrun -sdk iphoneos -f clang++)" export CC="$(xcrun -sdk iphoneos -f clang)"  
export CXXFLAGS="-arch arm64 -isysroot $SDKROOT -std=c++17 -stdlib=libc++ -miphoneos-version-min=13.0 -Wno-undefined-var-template" CFLAGS="-arch arm64 -isysroot $SDKROOT -miphoneos-version-min=13.0"

python3 waf configure --cross-compile-ios --lightweight= --fft=ACCELERATE --build-static --prefix=build/essentia-ios --include-algos=FrameCutter,Windowing,Spectrum,MelBands,FFT,Magnitude,TriangularBands
```

Combine libraries into xcframework:
```bash
mkdir essentia-simulator-fat

lipo -create \
  build/essentia-ios-sim/lib/libessentia.a \
  build/essentia-ios-sim-arm/lib/libessentia.a \
  -output build/essentia-simulator-fat/libessentia.a

xcodebuild -create-xcframework -library build/essentia-ios/lib/libessentia.a -library build/essentia-simulator-fat/libessentia.a -output Essentia.xcframework
```