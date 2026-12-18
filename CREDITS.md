# Credits

## ONNX Runtime Web
`shared/ort.min.js`, `shared/ort-wasm-simd-threaded.jsep.mjs`, `shared/ort-wasm-simd-threaded.jsep.wasm`, from onnxruntime-web 1.31.1.
https://github.com/microsoft/onnxruntime

MIT License. Copyright (c) Microsoft Corporation.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Real-ESRGAN compact (realesr-general-x4v3)
`shared/models/realesr-general-x4v3_dn50.onnx`
https://github.com/xinntao/Real-ESRGAN

Changes: converted from the released PyTorch weights to ONNX, with the `realesr-general-x4v3` and `realesr-general-wdn-x4v3` weights blended 50/50 (denoise strength 0.5).

BSD 3-Clause License. Copyright (c) 2021, Xintao Wang. All rights reserved.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
2. Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
3. Neither the name of the copyright holder nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## 2xNomosUni_span_multijpg
`shared/models/2xNomosUni_span_multijpg_fp32_opset17.onnx`, by Philip Hofmann.
https://github.com/Phhofm/models

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ . Used unchanged.

## YuNet face detector
`shared/models/face_detection_yunet_2023mar.onnx`, from OpenCV Zoo. Used unchanged.
https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet

MIT License. Copyright (c) 2020 Shiqi Yu.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## 4xNomosWebPhoto_RealPLKSR
`shared/models/4xNomosWebPhoto_RealPLKSR_fp32_opset17.onnx`, by Philip Hofmann.
https://github.com/Phhofm/models

Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/ . Used unchanged.

## JSZip, exifr, heic2any
`shared/lib/jszip.min.js` (JSZip 3.10.1, MIT or GPLv3, used under MIT; Copyright (c) 2009-2016 Stuart Knightley, David Duponchel, Franz Buchinger, Antonio Afonso), `shared/lib/exifr.full.umd.js` (exifr 7.1.3, MIT; Copyright (c) 2020 Mike Kovarik, Mutiny.cz), `shared/lib/heic2any.min.js` (heic2any 0.0.4, MIT; Copyright (c) 2020 Alex Corvi). Used unchanged. The MIT license text above applies to each.

## jpeg-js
The JPEG encoder inside `grade/index.html` is from jpeg-js (https://github.com/jdeal/jpeg-js), BSD 3-Clause, Copyright (c) 2014, Eugene Ware; based on work by Adobe Systems and Mozilla. See https://github.com/jdeal/jpeg-js/blob/master/LICENSE
