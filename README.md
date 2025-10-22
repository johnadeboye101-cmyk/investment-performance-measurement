# Investment Performance Measurement

This project implements a Clarity smart contract for investment portfolio analytics and performance tracking. Built for service providers who need reliable, on-chain performance measurement capabilities.

The contract handles the core metrics you'd expect - time-weighted returns, benchmark comparisons, and alpha calculations. I've also included performance attribution analysis since that's essential for understanding where portfolio returns actually come from.

Data structures use Clarity maps to store portfolio returns and attribution breakdowns efficiently. The contract owner can record new performance data, and anyone can query historical metrics through the read-only functions.

Pretty straightforward implementation that covers the main use cases for investment performance reporting on Stacks blockchain.
