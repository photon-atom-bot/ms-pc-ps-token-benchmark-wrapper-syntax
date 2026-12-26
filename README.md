# Sintaxe do wrapper de geração de tokens

Dedicated Microsoft PC Management validator consumer. This repository invokes exactly one validation from the upstream reusable suite; it does not duplicate the source implementation.

- **Validator ID:** `ps-token-benchmark-wrapper-syntax`
- **Purpose:** Verificar parsing do utilitário de benchmark token-a-token.
- **What it checks:** Confirma somente que o arquivo PowerShell do benchmark de geração token-a-token é analisável.
- **Suite:** [pinned upstream reusable workflow](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/.github/workflows/microsoft-pc-management-validation-suite.yml)
- **Pinned source revision:** `797d19f43d102209b4a4409535e5d1bc229c5aec`

## Upstream implementation

- [`Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Inference/Invoke-TokenGenerationBenchmarks.ps1`](https://github.com/alexandrepedrosaai/Windows-AGI-Mesh/blob/797d19f43d102209b4a4409535e5d1bc229c5aec/Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith/powershell/Inference/Invoke-TokenGenerationBenchmarks.ps1)

## Test evidence

- No dedicated test file; this consumer runs the source-script syntax validator.

## Invocation

On push to `main`, pull requests to `main`, or manual dispatch, `.github/workflows/validate-upstream.yml` calls the upstream suite with `validator_id: ps-token-benchmark-wrapper-syntax` and the pinned SHA above. Update both pins together when intentionally upgrading the suite/source revision.

The upstream validator command is:

```text
cd Microsoft-PC-Management/Agent-Management/OpenClawNET-Zenith && pwsh -NoLogo -NoProfile -Command '$t=$null;$e=$null;[System.Management.Automation.Language.Parser]::ParseFile((Resolve-Path "powershell/Inference/Invoke-TokenGenerationBenchmarks.ps1").Path,[ref]$t,[ref]$e)>$null;if($e.Count){$e;exit 1}'
```

## Limitations

- Não há teste dedicado para esse wrapper; sintaxe válida não mede token throughput nem acurácia.
- Requer pwsh 7 para parsing; executar o benchmark requer também .NET SDK, restore e ambiente apropriado.

This consumer reports upstream validation results; it does not patch or conceal failures in the source repository.
