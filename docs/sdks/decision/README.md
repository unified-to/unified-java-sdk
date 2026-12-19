# Decision

## Overview

### Available Operations

* [createGenaiDecision](#creategenaidecision) - Create a decision

## createGenaiDecision

Creates a GenaiDecision. Provide the unified GenaiDecision fields in the request body; they are mapped to the provider's API. Fields the integration does not support are not sent to it and are named in the `X-Unified-Ignored-Fields` response header. Returns the created GenaiDecision.

### Example Usage

<!-- UsageSnippet language="java" operationID="createGenaiDecision" method="post" path="/genai/{connection_id}/decision" example="genai_decision" -->
```java
package hello.world;

import java.lang.Exception;
import java.util.List;
import to.unified.unified_java_sdk.UnifiedTo;
import to.unified.unified_java_sdk.models.operations.CreateGenaiDecisionRequest;
import to.unified.unified_java_sdk.models.operations.CreateGenaiDecisionResponse;
import to.unified.unified_java_sdk.models.shared.*;

public class Application {

    public static void main(String[] args) throws Exception {

        UnifiedTo sdk = UnifiedTo.builder()
                .security(Security.builder()
                    .jwt(System.getenv().getOrDefault("JWT", ""))
                    .build())
            .build();

        CreateGenaiDecisionRequest req = CreateGenaiDecisionRequest.builder()
                .genaiDecision(GenaiDecision.builder()
                    .answers(List.of(
                        GenaiAnswer.builder()
                            .id("o0ysSc4S")
                            .type(GenaiAnswerType.SCORE)
                            .confidence(0.7631093072704971)
                            .probabilities(List.of(
                                GenaiAnswerProbability.builder()
                                    .option("qui")
                                    .probability(0.1041784395929426)
                                    .build(),
                                GenaiAnswerProbability.builder()
                                    .option("advenio")
                                    .probability(0.020018219016492367)
                                    .build()))
                            .score(0.19052154896780849)
                            .value("conor")
                            .build(),
                        GenaiAnswer.builder()
                            .id("clBft6dQ")
                            .type(GenaiAnswerType.CHOICE)
                            .confidence(0.8946057627908885)
                            .probabilities(List.of(
                                GenaiAnswerProbability.builder()
                                    .option("comitatus")
                                    .probability(0.7115685022436082)
                                    .build()))
                            .score(0.9313188439700752)
                            .value("spoliatio")
                            .build()))
                    .messages(List.of(
                        GenaiContent.builder()
                            .content("Aequitas voluptas carpo perferendis voluptates tamisium expedita urbanus.")
                            .images(List.of())
                            .role(Role.USER)
                            .build(),
                        GenaiContent.builder()
                            .content("Summisse temptatio vicissitudo alius patria tot perspiciatis triduana agnitio.")
                            .images(List.of())
                            .role(Role.SYSTEM)
                            .build()))
                    .questions(List.of(
                        GenaiQuestion.builder()
                            .id("x3Rd3fyG")
                            .instructions("Suggero dedico sumo theatrum conitor tres aestivus defendo damnatio terminatio.")
                            .type(GenaiQuestionType.BOOLEAN)
                            .options(List.of(
                                "vulgo",
                                "caterva"))
                            .build(),
                        GenaiQuestion.builder()
                            .id("MXDj653v")
                            .instructions("Voluptatem centum unde cervus defessus allatus amitto summisse.")
                            .type(GenaiQuestionType.BOOLEAN)
                            .options(List.of(
                                "vita",
                                "sursum"))
                            .build()))
                    .tokensUsed(325d)
                    .build())
                .connectionId("<id>")
                .build();

        CreateGenaiDecisionResponse res = sdk.decision().createGenaiDecision()
                .request(req)
                .call();

        if (res.genaiDecision().isPresent()) {
            System.out.println(res.genaiDecision().get());
        }
    }
}
```

### Parameters

| Parameter                                                                           | Type                                                                                | Required                                                                            | Description                                                                         |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `request`                                                                           | [CreateGenaiDecisionRequest](../../models/operations/CreateGenaiDecisionRequest.md) | :heavy_check_mark:                                                                  | The request object to use for the request.                                          |

### Response

**[CreateGenaiDecisionResponse](../../models/operations/CreateGenaiDecisionResponse.md)**

### Errors

| Error Type             | Status Code            | Content Type           |
| ---------------------- | ---------------------- | ---------------------- |
| models/errors/SDKError | 4XX, 5XX               | \*/\*                  |