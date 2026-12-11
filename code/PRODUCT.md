# IoT parking access application

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Next.js frontend, Supabase database and operator authentication, a local MQTT worker, and the existing local plate-recognition models. This follows section 9 of the supplied plate research, as requested by the user. No replacement framework is selected.

## Users

The student operates and demonstrates a Tunisian license-plate access-control project. The professor assesses the real model results, MQTT data transmission and command return path.

## Product Purpose

Observe the latest plate, determine whether it is on an allowlist, inspect entry history and send an OPEN_BARRIER command. Show separately when a command is queued, published and acknowledged.

## Operating Context

Existing detector and reader weights and saved development examples are local. No online broker account or original application exists, as confirmed by the user. The connected Supabase account has one inactive project not identified as this application. The application must remain honest about missing connections and replayed data.

## Capabilities and Constraints

Use the document's iotia/pc-01/detections and iotia/pc-01/commands topics. Use a hosted authenticated MQTT broker. The worker persists received events and handles commands. A tunnel is optional for a locally served web page or camera endpoint; MQTT clients establish outbound connections. Physical barrier hardware is unconfirmed; the first device command receiver is explicitly a simulator. No production connection or empirical accuracy is claimed by the initial build.

## Evidence on Hand

Parent-folder model archives, output/recognition development records, output/colab reader snapshots, and the supplied plate research PDF. One recorded OCR example is incorrect; the four development examples are not a benchmark.

## Product Principles

Show observed state rather than optimistic success. Keep model confidence distinct from accuracy. Never label a replay as fresh inference. Keep operator access and broker credentials separate. Preserve existing weights and source documents.
