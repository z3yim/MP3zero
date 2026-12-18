# MP3zero — تراخيص الأطراف الثالثة

إصدار الشروط 1.0 · سارية من 2026-12-17
Copyright © 2026 ZLM Software. جميع الحقوق محفوظة.

يقرأ MP3zero ملفات MP3 وFLAC وWAV وM4A ويكتبها بكوده الخاص، ولا يتضمن FFmpeg أو Python أو أي محرك آخر ولا يحتاج إليها. مكوّنات الأطراف الثالثة الوحيدة داخل MP3zero هي بيئة تشغيل Go ومكتبتها القياسية، المترجَمة داخل MP3zero.exe ومثبّته، والخطان Alexandria وJetBrains Mono المضمَّنان فيهما.

## بيئة تشغيل Go ومكتبتها القياسية (go1.27.4)
المصدر: https://go.dev · الترخيص: BSD-3-Clause

نص الترخيص الأصلي (يُعرض بالإنجليزية كما هو، لأن النص الأصلي هو الملزم):

Copyright 2009 The Go Authors.

Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:

- Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.
- Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.
- Neither the name of Google LLC nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## الخطوط: Alexandria وJetBrains Mono
يرسم MP3zero واجهته بخطين مضمَّنين دون تعديل داخل MP3zero.exe ومثبّته، ويُحمَّلان لـ MP3zero وحده (لا يُثبَّتان في Windows):

- Alexandria (خط متغيّر، عربي ولاتيني)، الإصدار 5.100. Copyright 2022 The Alexandria Project Authors (https://github.com/Gue3bara/Alexandria). المصدر: https://github.com/google/fonts/tree/main/ofl/alexandria
- JetBrains Mono (خط متغيّر)، الإصدار 2.211. Copyright 2020 The JetBrains Mono Project Authors (https://github.com/JetBrains/JetBrainsMono). المصدر: https://github.com/google/fonts/tree/main/ofl/jetbrainsmono

الخطان مرخَّصان بموجب رخصة SIL Open Font License الإصدار 1.1، ونصها الرسمي بالإنجليزية منسوخ أدناه، وهو متاح أيضاً مع أسئلة شائعة في: https://openfontlicense.org
تسمح الرخصة باستخدام الخطين وتضمينهما في البرامج وتوزيعهما معها بشرط أن ترافقهما الرخصة وإشعار حقوق النشر، ولا تسمح ببيع الخطين وحدهما.

### SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007

PREAMBLE The goals of the Open Font License (OFL) are to stimulate worldwide development of collaborative font projects, to support the font creation efforts of academic and linguistic communities, and to provide a free and open framework in which fonts may be shared and improved in partnership with others.

The OFL allows the licensed fonts to be used, studied, modified and redistributed freely as long as they are not sold by themselves. The fonts, including any derivative works, can be bundled, embedded, redistributed and/or sold with any software provided that any reserved names are not used by derivative works. The fonts and derivatives, however, cannot be released under any other type of license. The requirement for fonts to remain under this license does not apply to any document created using the fonts or their derivatives.

DEFINITIONS "Font Software" refers to the set of files released by the Copyright Holder(s) under this license and clearly marked as such. This may include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the copyright statement(s).

"Original Version" refers to the collection of Font Software components as distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting, or substituting -- in part or in whole -- any of the components of the Original Version, by changing formats or by porting the Font Software to a new environment.

"Author" refers to any designer, engineer, programmer, technical writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS Permission is hereby granted, free of charge, to any person obtaining a copy of the Font Software, to use, study, copy, merge, embed, modify, redistribute, and sell modified and unmodified copies of the Font Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components, in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled, redistributed and/or sold with any software, provided that each copy contains the above copyright notice and this license. These can be included either as stand-alone text files, human-readable headers or in the appropriate machine-readable metadata fields within text or binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font Name(s) unless explicit written permission is granted by the corresponding Copyright Holder. This restriction only applies to the primary font name as presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font Software shall not be used to promote, endorse or advertise any Modified Version, except to acknowledge the contribution(s) of the Copyright Holder(s) and the Author(s) or with their explicit written permission.

5) The Font Software, modified or unmodified, in part or in whole, must be distributed entirely under this license, and must not be distributed under any other license. The requirement for fonts to remain under this license does not apply to any document created using the Font Software.

TERMINATION This license becomes null and void if any of the above conditions are not met.

DISCLAIMER THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM OTHER DEALINGS IN THE FONT SOFTWARE.

## Windows
يستخدم MP3zero خطوطاً وواجهات برمجية جزءاً من Microsoft Windows (Segoe Fluent Icons أو Segoe MDL2 Assets للأيقونات، وSegoe UI فقط إذا تعذّر تحميل الخطين المضمَّنين)، ولا تُوزَّع مع MP3zero.

## أيقونة MP3zero
أيقونة MP3zero (ملف صوتي مع ممحاة) عمل أصلي لـ ZLM Software، مرسومة من أشكال هندسية، ولا تحتوي على رسوم أو خطوط أو صور لطرف ثالث. حقوق النشر © 2026 ZLM Software.
