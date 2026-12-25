# syntax=docker/dockerfile:1.7
# Static Tesseract OCR engine for Linux.
#
# scripts/engine.py build supplies every argument from engine/source-lock.json;
# each download is checked against its pinned digest. The engine decodes no
# image format itself: its consumer hands it an 8-bit PGM on stdin, so
# Leptonica is built without any codec and the executable links only
# Tesseract, Leptonica, musl, and the GCC runtime libraries, all statically.
ARG BASE_IMAGE
FROM ${BASE_IMAGE} AS build
ARG BASE_IMAGE
ARG TARGETARCH
ARG ENGINE_VERSION
ARG SOURCE_LOCK_SHA256
ARG TESSERACT_VERSION
ARG TESSERACT_URL
ARG TESSERACT_SHA256
ARG LEPTONICA_VERSION
ARG LEPTONICA_URL
ARG LEPTONICA_SHA256
ARG TESSDATA_FAST_COMMIT
ARG SOURCE_DATE_EPOCH

RUN apk add --no-cache build-base autoconf automake libtool pkgconf curl tar gzip jq

WORKDIR /src

RUN curl -fsSL -o leptonica.tar.gz "${LEPTONICA_URL}" \
 && echo "${LEPTONICA_SHA256}  leptonica.tar.gz" | sha256sum -c - \
 && tar -xzf leptonica.tar.gz && rm leptonica.tar.gz
RUN cd "leptonica-${LEPTONICA_VERSION}" \
 && ./configure --prefix=/opt/lept --disable-shared --enable-static --disable-programs \
      --without-zlib --without-libpng --without-jpeg --without-giflib --without-libtiff \
      --without-libwebp --without-libwebpmux --without-libopenjpeg \
      CFLAGS="-O2 -ffile-prefix-map=/src=." \
 && make -j"$(nproc)" && make install

RUN curl -fsSL -o tesseract.tar.gz "${TESSERACT_URL}" \
 && echo "${TESSERACT_SHA256}  tesseract.tar.gz" | sha256sum -c - \
 && tar -xzf tesseract.tar.gz && rm tesseract.tar.gz
# The legacy recognizer stays in: orientation detection (osd) runs on it.
RUN cd "tesseract-${TESSERACT_VERSION}" \
 && ./autogen.sh \
 && PKG_CONFIG_PATH=/opt/lept/lib/pkgconfig ./configure --prefix=/opt/tess \
      --disable-shared --enable-static --disable-openmp --disable-graphics --disable-doc \
      --without-archive --without-curl \
      CXXFLAGS="-O2 -ffile-prefix-map=/src=." \
 && make -j"$(nproc)" LDFLAGS="-all-static" && make install

COPY source-lock.json /in/source-lock.json
COPY licensing/ /in/licensing/
RUN set -eu; \
    echo "${SOURCE_LOCK_SHA256}  /in/source-lock.json" | sha256sum -c -; \
    mkdir -p /out/ocr/bin /out/ocr/tessdata /out/ocr/licenses; \
    cp /opt/tess/bin/tesseract /out/ocr/bin/tesseract; \
    strip /out/ocr/bin/tesseract; \
    cd /out/ocr/tessdata; \
    jq -r '.sources.tessdata_fast.files | to_entries | sort_by(.key)[] | "\(.key)\t\(.value.sha256)\t\(.value.bytes)"' \
      /in/source-lock.json > /tmp/tessdata.tsv; \
    test -s /tmp/tessdata.tsv; \
    while IFS="$(printf '\t')" read -r name sha expected_bytes; do \
      curl -fsSL -o "${name}" \
        "https://raw.githubusercontent.com/tesseract-ocr/tessdata_fast/${TESSDATA_FAST_COMMIT}/${name}"; \
      echo "${sha}  ${name}" | sha256sum -c -; \
      actual_bytes="$(stat -c %s "${name}")"; \
      [ "${actual_bytes}" = "${expected_bytes}" ]; \
    done < /tmp/tessdata.tsv; \
    rm /tmp/tessdata.tsv; \
    cd /out/ocr/licenses; \
    cp "/src/tesseract-${TESSERACT_VERSION}/LICENSE" LICENSE-tesseract; \
    cp "/src/leptonica-${LEPTONICA_VERSION}/leptonica-license.txt" LICENSE-leptonica; \
    jq -r '[ \
      [.sources.musl.copyright_path, .sources.musl.copyright_sha256], \
      [.sources.gcc_runtime.gpl3_path, .sources.gcc_runtime.gpl3_sha256], \
      [.sources.gcc_runtime.exception_path, .sources.gcc_runtime.exception_sha256] \
    ][] | "\(.[0])\t\(.[1])"' /in/source-lock.json > /tmp/licenses.tsv; \
    test -s /tmp/licenses.tsv; \
    while IFS="$(printf '\t')" read -r relpath sha; do \
      name="${relpath#engine/licensing/}"; \
      cp "/in/licensing/${name}" "${name}"; \
      echo "${sha}  ${name}" | sha256sum -c -; \
    done < /tmp/licenses.tsv; \
    rm /tmp/licenses.tsv; \
    cp /in/source-lock.json /in/licensing/NOTICES-tesseract.md /out/ocr/

# provenance.json records what went into the archive, including the Alpine
# packages the toolchain came from, which the base image digest does not fix.
RUN set -eu; cd /out/ocr; \
    BIN_SHA="$(sha256sum bin/tesseract | cut -d' ' -f1)"; \
    BIN_BYTES="$(stat -c %s bin/tesseract)"; \
    APK="$(apk info -v 2>/dev/null | sort | tr '\n' ' ' | sed 's/ $//')"; \
    GCC_PKG="$(apk info -v 2>/dev/null | grep '^gcc-' | head -1)"; \
    printf '%s\n' \
      '{' \
      "  \"engine_version\": \"${ENGINE_VERSION}\"," \
      "  \"platform\": \"linux-${TARGETARCH}\"," \
      "  \"source_lock_sha256\": \"${SOURCE_LOCK_SHA256}\"," \
      "  \"tesseract\": {\"version\": \"${TESSERACT_VERSION}\", \"sha256\": \"${TESSERACT_SHA256}\"}," \
      "  \"leptonica\": {\"version\": \"${LEPTONICA_VERSION}\", \"sha256\": \"${LEPTONICA_SHA256}\"}," \
      "  \"tessdata_fast\": {\"commit\": \"${TESSDATA_FAST_COMMIT}\"}," \
      "  \"gcc_runtime\": {\"package\": \"${GCC_PKG}\"}," \
      "  \"build\": {\"base_image\": \"${BASE_IMAGE}\", \"packages\": \"${APK}\", \"source_date_epoch\": ${SOURCE_DATE_EPOCH}}," \
      "  \"binary\": {\"sha256\": \"${BIN_SHA}\", \"bytes\": ${BIN_BYTES}}" \
      '}' > provenance.json; \
    printf '%s\n' "${ENGINE_VERSION}" > VERSION

RUN set -eu; cd /out; \
    NAME="paintedwolf-tesseract-${ENGINE_VERSION}-linux-${TARGETARCH}"; \
    find ocr -exec touch -h -d "@${SOURCE_DATE_EPOCH}" {} +; \
    tar --sort=name --mtime="@${SOURCE_DATE_EPOCH}" --owner=0 --group=0 --numeric-owner -cf - ocr \
      | gzip -n -9 > "/out/${NAME}.tar.gz"

FROM scratch AS artifact
COPY --from=build /out/*.tar.gz /
