# Models

## Games Manager

  ### State
    * Running Games

  ### Behavior
    * Create Game
    * Get Available Games
    * Does Game Exist
    * Get Game
    * Finish Game

## Game

  ### State
    * Players
    * Event Emitter
    * Cells
    * Turn
    * Status

  ### Behavior
    * Generate Cells
    * Generate Path
    * Add Player
    * Does Player Exist
    * Get Players Name
    * Start
    * Roll Dice
    * Update Current Player
    * Increment Current Player Chances
    * Decrement Current Player Chances
    * Get Status
    * Update Status
    * Has Won

## Player

  ### State
    * Coins
    * Color
    * Path
    * Event Emitter

  ### Behavior
    * Move Coin
    * Get Movable Coins
    * Set Coin Position
    * Get Status

## Coin

  ### State
    * Id
    * Color
    * Position
    * Event Emitter

  ### Behavior
    * Get Position
    * Set Position
    * Get Color
    * Get Status
    * Die

## Path

  ### State
    * Cells

  ### Behavior
    * Get Next Position
    * Change Coin Position

## Turn

  ### State
    * Player Ids
    * Current Player Id
    * Current Player Chances

  ### Behavior
    * Update Current Player
    * Increase Chance
    * Decrease Chance

## Cell

  ### State
    * Id
    * Coins

  ### Behavior
    * Add Coin

## Safe Cell _(extends Cell)_

  ### State
    * Id
    * Coins

  ### Behavior
    * Add Coin
    * Remove Coin

## Unsafe Cell _(extends Cell)_

  ### State
    * Id
    * Coins

  ### Behavior
    * Add Coin
    * Remove Coin
    * Kill Coin

## Destination Cell _(extends Cell)_

  ### State
    * Id
    * Coins

  ### Behavior
    * Add Coin
    * Get Number Of coins

## Home Cell _(extends Cell)_

  ### State
    * Id
    * Coins

  ### Behavior
    * Add Coin
    * Remove Coin

[Home](HOME)
