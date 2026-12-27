# NCRL 1.0 · No Capture Reciprocal Library License

[简体中文](README.md) · English · [Full licence](LICENSE)

NCRL is a source-available licence for software libraries and SDKs. Developers can link the library into commercial applications and keep their application code proprietary. When they distribute the combination, users must be able to obtain the library source and replace or relink the library.

What should an organisation give back when it trains models on publicly available work, yet reserves some research capabilities for itself or a few partners? Under NCRL, when both the organisation and its use of the library meet specific conditions, it must release the affected model versions so others can run and study them.

## When does model disclosure apply?

1. **Who is using the library? (§3)** A group trains or commissions a general-purpose or foundation model using publicly available third-party works. It also materially restricts public research in ways its privileged version does not, or reserves frontier capabilities for selected outsiders. Check the exceptions in §3.3. Size, pricing or closed weights alone do not trigger coverage. Contractors acting for a covered group are covered only within the relevant activity.
2. **How is the library used? (§4)** Look for material use in training, fine-tuning, distillation, evaluation that informs model selection, or integration into inference, serving or agent systems. Unrelated business uses fall outside this duty. Specific exceptions apply to ephemeral inference, read-only benchmarking and promptly discarded accidental collection.
3. **What must be released, and when? (§5)** Release the affected version’s architecture, tokenizer, weights, working inference code and checksums. The deadline is the earlier of first external availability and 30 days after the relevant run ends or a qualifying checkpoint is first retained, whichever event starts the clock first. For a model already available externally, disclose before qualifying integration begins. See §5.4 for internal deployments and other cases.

For example, a company using the library in accounting software follows the ordinary licence terms. If the same company falls under §3 and integrates the library into a live inference service, it must also assess disclosure for that model. Other models simply running on the same machine are unaffected.

## Adopt NCRL in a project

1. Confirm you have authority to license the relevant code. Identify the versions and paths covered, document third-party exclusions, and preserve copyright and upstream notices. Earlier grants remain in effect.
2. Save the [versioned English text](https://github.com/ZTJun/NCRL/blob/v1.0/LICENSE) unchanged as `LICENSE` in the applicable directory. Describe its scope in your project documentation and use this custom identifier in the relevant source headers:

   ```text
   SPDX-License-Identifier: LicenseRef-NCRL-1.0
   ```

3. When distributing, include the licence and notices, provide complete library source and enable replacement or relinking under §2. Static linking may require object files, tools and installation instructions.

`LicenseRef-NCRL-1.0` is a custom identifier. NCRL is source-available, has no OSI approval and makes no claim of compatibility with GNU licences. Version 1.0 does not automatically upgrade. The [English licence](LICENSE) controls; this guide is explanatory.

## Design influences

[MITNC-1.1](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE) informed the conduct criteria, [Open Claude](https://github.com/KenRouKoro/licenses/blob/main/clauses/OC-1.0-LGPL3.txt) inspired model disclosure, and [LGPLv3](https://www.gnu.org/licenses/lgpl-3.0.html) informed the library linking and modification rules. NCRL was drafted independently and names no company.
